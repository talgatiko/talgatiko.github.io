---
title: A Neural Network That Fits in GPU Registers
description: An LT-LM study of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-gpu-registers.md
source_sha256: b8fce4f587eba7dd394406d4a89325dcccb87ab6f782fe1121d0e2fe8ac743d6
approval_sha256: b8fce4f587eba7dd394406d4a89325dcccb87ab6f782fe1121d0e2fe8ac743d6
translation_source_sha256: b8fce4f587eba7dd394406d4a89325dcccb87ab6f782fe1121d0e2fe8ac743d6
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# A Neural Network That Fits in GPU Registers

*LT-LM. What Next-Generation Neural Networks Could Look Like · Article 4*

Suppose I allocate 21 MiB of register memory to the computational core. How much of a neural network will fit there if I also leave room for the computation itself?

I will start with this amount because, in LT-LM Micro, I want to load the weights of the repeated layers once and use them until the conversation ends. The large bank will remain off-chip. Each time, the network will select a small record from it. The part of the network that processes these records over and over will have to stay on-chip.

This problem also has a second boundary. The registers set an upper limit on the number of weights that can be kept on-chip. I would like to find the lower limit by shrinking the core until it can just barely handle the same tasks within the allotted time. Where that boundary lies may also depend on what exactly we put in the bank.

Back in 2016, the authors of [Persistent RNNs](https://proceedings.mlr.press/v48/diamos16.html) showed how to keep reusable recurrent network weights on the GPU chip between computation steps. With small batches, this improved performance. The [Baidu implementation](https://github.com/baidu-research/persistent-rnn) is also still available.

## A Placement Problem

The RTX 5080 has 84 streaming multiprocessors, or SMs. Each has [65 536 registers of 32 bits](https://docs.nvidia.com/cuda/blackwell-tuning-guide/index.html). In total, that is 22 020 096 bytes, or 21 MiB. The RTX 5090 has 170 such multiprocessors. For one copy of the core, we will use 84 of them and allocate 21 million bytes to weights and working data.

Each thread has its own registers. A weight must therefore remain with the thread that will use it on every pass.

One long-running CUDA kernel launch covers the entire token sequence. Within it, the program processes the next position, selects a token, updates the history, and moves on to the next position. At startup, it loads the weights of the repeated block. On each subsequent pass, the operands these weights work on change.

There are two related concepts here. By Micro's computational core, I mean the repeated part of the neural network. A CUDA kernel is a program launched on the GPU. Whether the former fits in registers depends on how the latter distributes work among threads.

## A Worked Example — LT-LM Micro-11M / 30.5M / 20GB

In [Loop-and-Table LM](https://talgatiko.github.io/ru/blog/loop-and-table-lm/), I considered a network with a billion parameters. Here, we will shrink the repeatedly used part to **11.6 million weights**. Including the vocabulary and projections, that gives **30.5 million parameters** outside the bank. The third number in the name denotes **20 GB** of trainable memory.

Including the bank, the network contains about **20.03 billion parameters**. Every pass uses all the weights of the repeated block and only a small part of the bank.

For the main example, we will use an RTX 5090. We will size the core so that one copy fits on an RTX 5080 and two can be tested on an RTX 5090. The state width is 4 096. On each pass, the network reads one row as a feature vector and produces one token over 30–64 passes.

With a row length of 2 048 bytes and an INT8 format, each row holds 2 048 trainable values. The entire bank contains 9 765 625 rows.

The working state consists of 64 groups of 64 numbers. Each group corresponds to its own row fragment of 32 numbers. In the simplest version, these numbers occupy the first 32 positions of the memory input, while the other 32 are filled with zeros. This preserves the matrix dimensions and lets us test separately how the network uses information from the bank.

The diagram shows one copy of the core on an RTX 5090. The entire 20 GB bank fits in its video memory.

```mermaid
flowchart TD
    init["Однократная загрузка весов при запуске"] --> reg
    subgraph gpu["RTX 5090 · 32 ГБ"]
        subgraph chip["Вычислительная часть GPU"]
            reg["Регистры потоков · 11,61 млн весов INT8"]
            compute["Одна копия · 84 блока · общая ширина состояния 4096"]
            local["Shared Memory · локальные суммы"]
            exchange["Обмен состоянием между блоками через буферы и L2"]
            reg --> compute
            compute --> local --> exchange
            exchange -->|Следующий проход| compute
        end
        subgraph vram["Видеопамять"]
            bank[("Банк знаний · 20 ГБ")]
            history[("Индивидуальный KV-кеш")]
            vocab["Словарь и выходная проекция"]
        end
        compute -->|Один адрес за цикл| bank
        bank -->|Одна строка · 2048 байт| compute
        history --> compute
        exchange -->|После последнего прохода| vocab
        vocab --> token["Выбор следующего токена"]
        token -->|Следующая позиция| compute
        exchange -->|Одна запись на позицию| history
    end
```

## What Makes Up the 11.6 Million Weights

One ordinary square matrix of 4 096 × 4 096 would require 16.78 million weights. Placing it in the RTX 5080's registers would leave little working space. Splitting the vector into groups that exchange data allows us to retain a width of 4 096.

The computation is divided into 84 blocks of 384 threads. Of these, 64 blocks each produce 64 components of the main state. Another 20 prepare additional information.

| Blocks | Count | Work per pass |
|---|---:|---|
| 0–47 | 48 | Each processes 32 numbers from the shared row |
| 48–63 | 16 | Process the remaining fragments of the same row and incorporate the client's history |
| 64–79 | 16 | Transform different combinations of state fragments |
| 80 | 1 | Produces the address for the next read |
| 81–83 | 3 | Transform the state and regulate the contribution of the row read |

Each block receives 256 numbers. For a main block, these are three parts of the current state and one memory input, each with 64 components. In blocks 48–63, the result of attention over the history occupies eight free positions in this input. First, two 240 × 256 matrices compute features and regulate their contribution. Then a 64 × 240 matrix returns the result to a space of 64 numbers. This is a local version of the SwiGLU transformation.

Each block has 2 × 240 × 256 + 64 × 240 = 138 240 weights. Across all 84 blocks, there are **11 612 160**. Different blocks have their own weight sets. On each repeated pass, every block reuses the same set.

| Register allocation | Per thread | Across 84 blocks |
|---|---:|---:|
| 360 INT8 weights | 90 | 11.61 MB |
| Scales and constants | 6 | 0.77 MB |
| Intermediate values | 40 | 5.16 MB |
| Addresses, control, and reserve | 24 | 3.10 MB |
| **Total** | **160** | **20.64 MB** |

One 32-bit register holds four INT8 weights. The [DP4A instruction](https://docs.nvidia.com/cuda/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__INT.html) multiplies them by four input vector values and sums the results. For DP4A, the input values must also be converted to INT8, including after the nonlinear transformation. Quantization and rescaling time are included in the cycle budget. Each thread performs 90 such operations per pass. The results from different threads must then be summed, nonlinear transformations performed, and data exchanged. These actions may take more time than the multiplications themselves.

A vocabulary of 32 768 tokens with vectors of length 512 and a 512 × 4 096 matrix used in both directions add 18 874 368 weights. The total outside the bank is 30 486 528 parameters. Vocabulary processing and token selection time are included in the generation budget.

## How Information Moves Through the Network

If each group always reads only its own part of the state, we will get 64 almost independent computing units. On every pass, each group therefore also looks at two neighbors, with the distance to them changing.

Let us number the groups around a circle from 0 to 63. Group g reads itself, g+d, and g+2d. On the first four passes, d takes the values 1, 3, 9, and 27 in sequence. After reaching the end of the circle, we continue from zero.

After the first pass, three original groups could have influenced one group's result. After the second, nine; after the third, 27; after the fourth, all 64. This is easy to check by enumerating the sums of four steps with coefficients 0, 1, and 2. Tasks that require linking facts will show whether useful information survives this process.

## Exactly When the Next Address Becomes Available

After learning the capital's name from the first record, I want to find out its population immediately. When can the processor start the next read? In the following scheme, address computation overlaps with processing the current row.

```mermaid
flowchart TD
    start["Токены и состояние x₀"] --> addr["Первый адрес по последним токенам"]
    addr --> p1["Цикл 1 · чтение одной строки и обработка x₀"]
    start --> q2["Адрес для цикла 2 по x₀"]
    p1 --> x1["Состояние x₁ с результатом первого чтения"]
    x1 --> p2["Цикл 2 · чтение одной строки и обработка x₁"]
    q2 --> p2
    x1 --> q3["Адрес для цикла 3 по x₁"]
    p2 --> x2["Состояние x₂"]
    x2 --> p3["Цикл 3 · чтение одной строки с учётом результата цикла 1"]
    q3 --> p3
    p3 --> next["Продолжение цикла до выбора токена"]
```

The control block computes the next address from the state at the start of the cycle. Meanwhile, the other blocks process the current row. All blocks synchronize at the end of the cycle. Imagine that the network is looking for the population of the capital of the fictional country Alvera. Suppose the network discovers on the first pass that the capital is called Taris. It will only be able to use this name to select a row on the third pass.

We could compute the address immediately after updating the state. Information about Taris would then influence the second read. The extra wait makes sense if the network can link more facts within the allotted time. In both cases, exactly one row is read per cycle.

| How we select the address | When the result of the first read can be used | Where the time goes |
|---|---|---|
| Update the state first, then compute the address | On the second read | The next request waits for computation to finish |
| Compute the address in parallel with row processing | On the third read | The second request has already been determined from the previous state |
| Predict the address in advance and check it after updating the state | On the second read | A misprediction requires an additional read |

In the last version, the network uses one row per pass but may request two. In the [speed estimate](https://talgatiko.github.io/en/blog/lt-lm-home-speed/), I will separately estimate how much time a correct prediction could save.

## How to Teach the Network to Select an Address

For the first read, we could use a hash of the last three tokens, then let the control block select the record. Another option is to include part of the previous record in the query. I would test which of these methods works better with new knowledge on the same set of tasks.

Moving from continuous numbers to an integer address changes the nature of training. When the network makes a mistake, we can adjust the contents of the selected row. But an ordinary gradient through a discrete index will not tell us which of several million other rows would have been better.

To begin with, we will give the network tasks where the correct addresses are known in advance. Then we will remove the hints and check how the search routes have changed.

## A Shared History for All Passes

After selecting a token, I want to leave one record of its position in memory. Future queries will access it for a key K and a value V. This kind of history is commonly called a KV cache. Keeping a separate copy for every pass would be particularly expensive.

The state for a position is written once, after the final pass. On each subsequent pass, the query to the history may differ, while the stored keys and values remain shared.

| Size of K and V in each of 16 heads, INT8 | Bytes per position | 128 000 tokens | 1 million tokens | Reading 256 positions per pass |
|---|---:|---:|---:|---:|
| 8 + 8 | 256 | 32.8 MB | 256 MB | 64 KiB |
| 16 + 16 | 512 | 65.5 MB | 512 MB | 128 KiB |
| 32 + 32 | 1 024 | 131.1 MB | 1.024 GB | 256 KiB |

If we keep a separate history for each of 64 passes, even the first row of the table requires 16.384 GB for a million tokens. A shared cache for all passes is therefore one of the design's main assumptions.

First, we read the last 256 positions. Then we will retain 128 recent positions and select another 128 from the distant history. We will include search time in token latency.

There is another consequence. With 64 passes and the smallest KV cache size, the network requests 4 MiB of history and 128 KiB of bank data per token. **The history generates 32 times as much logical traffic as the knowledge bank.** If the same 256 positions are read on every pass, the cache may handle a substantial part of the work. If the positions keep changing, the result will be different.

## What Fits on One GPU

| Resource | RTX 5080 | RTX 5090 | B200 |
|---|---:|---:|---:|
| Multiprocessors | 84 | 170 | 148 |
| Register memory | 21 MiB | 42.5 MiB | 37 MiB |
| L2 | 64 MiB | 96 MiB | 126 MiB |
| Video memory | 16 GB | 32 GB | 180 GB |
| Peak video memory bandwidth | 960 GB/s | 1 792 GB/s | 8 000 GB/s |
| Example placement of a 20 GB bank | 12 GB on the card and 8 GB in RAM | Entirely on the card | Entirely on the card |

The comparison sources are the [GeForce specifications summary](https://zolotukhin.ai/zinc/docs/nvidia-gpu-reference/), [NVIDIA's B200 documentation](https://docs.nvidia.com/reference-architectures/hgx-ai-factory-h100-h200-b200/components), and the [JAX Scaling Book](https://github.com/jax-ml/scaling-book/blob/main/gpus.md). In these calculations, GB means a billion bytes, KiB means 1 024 bytes, and MiB means 1 048 576 bytes.

The B200 memory capacity is taken from the [DGX B200 specifications](https://docs.nvidia.com/dgx/dgxb200-user-guide/introduction-to-dgxb200.html). Eight accelerators have 1 440 GB between them, or 180 GB each. For this card, I use the SM count and L2 size from the JAX Scaling Book.

The RTX 5090 offers another possibility. We could split each of the 84 blocks into two parts and use 168 SMs. We could also try serving two conversations with two copies of the core and a shared bank. In the first case, latency for one person matters; in the second, total tokens per second. For the B200, we also need to check the cost of communication between the two dies of one GPU.

## How to Test the Design

I would start with two independent programs. The first performs the mathematical operations straightforwardly and provides a reference answer. The second is designed to keep the weights resident. Experiment numbers here and below are shared across the entire series.

<a id="experiment-1"></a>

### Experiment 1. Do the Weights Stay in Registers?

Generate varied weights, inputs, and a table. Write a reference implementation that can be used to check the result of each pass. In the accelerated version, preserve the actual dependencies of addresses on previous states. If we list all future rows in advance, we will be measuring a different task.

Compare three implementations of the same computation. In the first, weights are read normally; in the second, they are assigned [higher priority in L2](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/l2-cache-control.html); in the third, the threads of one CUDA kernel keep them resident.

Check the machine code and memory profile. We want to know whether the compiler has spilled weights to external memory and whether the program rereads them when moving from one token to the next. Test 30, 32, 48, and 64 passes. On each card, separately measure the median and 95th percentile of pass time and time between tokens. Include the vocabulary and token selection. For a long-running launch under Windows, account for [driver execution time limits](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/timeout-detection-and-recovery).

<a id="experiment-3"></a>

### Experiment 3. How the Network Selects a Row

With one read per cycle, compare three ways to select a row. The first uses only the latest tokens, the second uses the current state, and the third uses a combination of tokens and state. Keep the bank and core sizes, training data, and number of steps the same for all three.

For each task, record the address sequence. Compare search routes for paraphrases of the same question and for similar questions about different entities.

Measure the number of unique addresses, the proportion of rows that have never been updated, the frequency of repetitions within one chain, and the share of accesses to the most popular rows. If the model keeps circling among a few addresses, a large number of passes alone tells us little.

<a id="experiment-4"></a>

### Experiment 4. What Additional Passes Contribute

On one trained model, successively allow 1, 2, 4, 8, 16, 32, 48, and 64 passes. For a fair comparison, include these depths in training or explicitly mark those the model was not trained on.

For each pass count, compare three modes. In the first, the network receives the same information every time. In the second, it changes the address based on the state. In the third, it continues computing after the first read without receiving new rows. This can reveal what helped it answer: extra time for reasoning or access to new records.

Then compare immediate use of a discovered fact for the next address with use delayed by one step. Test early stopping on simple tasks. The desired result is a quality curve as a function of microseconds spent.

<a id="experiment-6"></a>

### Experiment 6. How Small Can the Core Become?

We will retain a width of 4 096, the same data, and one bank format. We will change the intermediate dimension of the local block. With 84 blocks, the core will have 84 × 576 × H weights, where H is the inner layer width.

| H | Weights in the repeated core | What we are testing |
|---:|---:|---|
| 60 | 2.90 million | Lower reference point for quality |
| 120 | 5.81 million | Whether additional depth can replace half the weights |
| 240 | 11.61 million | Main version with register-resident weights |
| 480 | 23.22 million | Larger control with a different weight placement |

We will run three sets of comparisons. In the first, we will fix the number of passes; in the second, the total amount of matrix computation; in the third, the time allotted to produce an answer.

<a id="experiment-8"></a>

### Experiment 8. What Work to Assign to a Row and When to Stop Searching

First, with the same volume of data read, we will compare a feature vector, additional weights, and their combination. For each version, we will check whether direct participation of the row in selecting the next address helps.

Then we will let the network stop searching on its own. We will compare it with two fixed-depth versions, with and without the pass number supplied. We will examine the distribution of cycle counts for simple and compound questions. For a mode that produces several tokens per cycle, we will account for the cost of generating the entire sequence and updating the history.

## What the First Test Setup Should Show

Even if all 11.6 million weights fit in registers, I will want to see two more numbers. How long does the fastest group wait for the slowest, and how long does communication between them take? If waiting consumes all the savings from weight placement, my next step will be to change the connections between the groups.

And if the version with weights in the L2 cache turns out to be the fastest, we will have room to enlarge the core. In that case, the original question about 21 MiB will have helped us find a useful boundary even if we cross it in the final version.

---

[Introduction](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/) · [All Articles](https://talgatiko.github.io/en/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/en/blog/lt-lm-experiments/)

Next — [A Thousand Tokens per Second on a Home GPU](https://talgatiko.github.io/en/blog/lt-lm-home-speed/)
