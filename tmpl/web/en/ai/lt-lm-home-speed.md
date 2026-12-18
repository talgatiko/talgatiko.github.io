---
title: A Thousand Tokens per Second on a Home Graphics Card
description: An LT-LM exploration of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-home-speed.md
source_sha256: d130cbeb8f47f8c964b98ee1118b0bc7bccff799d6a574b9184eb344491f7a86
approval_sha256: d130cbeb8f47f8c964b98ee1118b0bc7bccff799d6a574b9184eb344491f7a86
translation_source_sha256: d130cbeb8f47f8c964b98ee1118b0bc7bccff799d6a574b9184eb344491f7a86
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# A Thousand Tokens per Second on a Home Graphics Card

*LT-LM. What the next generation of neural networks could look like · Article 5*

Imagine that the graphics card has already read my question. Now I want a thousand tokens in a second. If the answer requires 64 sequential memory accesses for each token, in that second it will have to select an address, retrieve data, and perform computations 64 thousand times. At which step will we lose the most time?

For the calculation, I will use LT-LM Micro. The weights of a small repeated part of the network, about 11.6 million numbers, stay in the registers of an [RTX 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/). A 20 GB bank sits in video memory. In each cycle, the core requests one 2 048-byte row from it. The information it needs may be anywhere in the bank.

Over 64 passes, we get 128 KiB. The ratio of 20 billion bytes to 131 072 bytes is about 153 thousand. This compares against one complete read of the weights of a 20 GB dense network. Will it help if, after every read, the whole machine waits for one late fragment?

## The Time Budget per Token

To produce a thousand tokens per second, one at a time, we need to stay within a millisecond per token. Suppose the input and output projections, token selection, and other operations outside the loop take 40 µs. That leaves 960 µs for all the repetitions.

| Passes | Bank rows per token | Data read from the bank | Scalar operations in the core matrices | Pass budget for 1 000 tokens/s |
|---:|---:|---:|---:|---:|
| 30 | 30 | 60 KiB | 697 million | 32 µs |
| 32 | 32 | 64 KiB | 743 million | 30 µs |
| 48 | 48 | 96 KiB | 1.115 billion | 20 µs |
| 64 | 64 | 128 KiB | 1.486 billion | 15 µs |

The speed in tokens per second equals 1 000 000 / (time outside the loop + number of passes × time per pass), with all times expressed in microseconds.

| Time per pass | 30 passes | 32 passes | 48 passes | 64 passes |
|---|---:|---:|---:|---:|
| 5 µs | 5 263 | 5 000 | 3 571 | 2 778 |
| 10 µs | 2 941 | 2 778 | 1 923 | 1 471 |
| 15 µs | 2 041 | 1 923 | 1 316 | 1 000 |
| 25 µs | 1 266 | 1 190 | 806 | 610 |
| 40 µs | 806 | 758 | 510 | 385 |

This table lets us formulate a task for a programmer. Even before training, we can use random weights, make the address of each new request depend on the computations, and measure whether we can get below 15 µs with 64 passes. What matters here is the speed of the slowest group. If one of the 16 attention heads is delayed, the others wait for it at the shared barrier.

One address determines the entire row. Its 2 048 bytes are read in parallel as 64 blocks of 32 bytes. The profiler will show the number of physical transactions, the latency of the last fragment, and the L2 hit rate.

In the table, I count multiplication and addition as two operations. The figures in the matrix computation column come from the 11 612 160 weights in the repeated part. The time per pass also includes attention to the conversation history, lookup, data exchange, and waiting for the other groups.

Over 64 passes, each of the core's 11 612 160 weights is used 64 times. That gives 743 178 240 weight applications. Including the vocabulary and projections, the counting method used here gives about 762 million. A single pass through a dense network with 762 million parameters would require roughly the same number of weight applications.

In Micro, the same core matrices do the work all 64 times. As long as we can keep them in registers, we can increase the amount of computation without rereading these matrices from video memory. Will reusing the same weights be enough to solve equally difficult tasks?

## How to Read the Speedup Estimates

A dense network with 20 billion parameters and one-byte weights makes a suitable comparison. When generating one sequence with one complete weight read per token, transferring 20 GB takes 11.16 ms even at the RTX 5090's peak bandwidth. That is about 90 tokens/s. For the basic Loop-and-Table LM, with a 1 GB core and two complete reads, the figure is about 1.12 ms, or 896 tokens/s based on memory bandwidth alone.

If we want a tenfold difference on the RTX 5090 relative to 11.16 ms, we have about 1.116 ms per token. Let us allocate 40 µs to operations outside the loop. With 64 passes, each must fit within **16.8 µs**, including the bank access.

With 32 passes of 10 µs and 40 µs outside the loop, we get 0.36 ms per token. Let us see how the gain changes if we give the network more time to work with memory.

| Scenario on one RTX 5090 | Micro time per token | Ratio of 11.16 ms to Micro's time |
|---|---:|---:|
| 32 passes of 10 µs | 0.36 ms | 31 |
| 64 passes of 10 µs | 0.68 ms | 16.4 |
| 64 passes of 15 µs | 1.00 ms | 11.2 |
| 64 passes of 16.8 µs | 1.115 ms | 10.0 |
| 64 passes of 34 µs | 2.216 ms | 5.0 |

What matters to me here is the range from 17 to 34 µs. Within it, we can double the time spent finding and processing each record and still expect a fivefold gain relative to the dense network's weight-reading limit.

There are two independent tasks in this comparison. The first is to show that the small core really does fit within the allotted time. The second is to find out on which questions its answers are as useful as those of the large model. A table of 20 billion numbers and a dense network with the same number of weights may store knowledge with completely different efficiency. The final comparison therefore needs to account for both time and the proportion of correct answers on the same tasks.

## When a Request Can Be Sent in Advance

If the address is calculated from the latest words, it can be prepared before the next layer starts working. But if we are looking up the population of a city whose name the network has just learned from another record, we have to choose between two execution methods.

```mermaid
flowchart TD
    S["Состояние перед проходом"] --> R["Прочитать и обработать запись"]
    S --> P["Параллельно предсказать следующий адрес"]
    P --> L["Начать предварительное чтение"]
    R --> A["Вычислить нужный адрес по результату"]
    A --> C{"Адрес угадан?"}
    L --> C
    C -->|Да| U["Использовать готовую строку"]
    C -->|Нет| M["Дождаться нужной строки"]
    U --> N["Следующий проход"]
    M --> N
```

I would try giving a small predictor access to the network's state at the start of the pass. While the core works, the predictor requests the next row. On a miss, the bytes already transferred will be wasted, but on a hit, part of the latency will disappear. Suppose four of the five microseconds of waiting can be hidden. Predicting transitions between 64 passes gives us 63 attempts. With a 50% hit probability, this saves an average of 126 µs per token. The predictor's own work and the costs of extra reads must fit within those 126 µs.

## How Many Weights We Can Afford to Load on Each Pass

For Micro, I chose a 2 KiB row. If it stores a program, meaning the weights of the next transformation, I want to understand how large it can be while retaining the reduction in read volume. Let us keep the same 64 passes. For simplicity, each time we take a new program, read it in full from external memory, and compare the total with one read of 20 GB of dense network weights.

| Program per pass | Data read over 64 passes | How many times less than 20 GB |
|---|---:|---:|
| 2 KiB | 128 KiB | 152 588 |
| 16 KiB | 1 MiB | 19 073 |
| 64 KiB | 4 MiB | 4 768 |
| 256 KiB | 16 MiB | 1 192 |
| 1 MiB | 64 MiB | 298 |
| 11 612 160 bytes, Micro's entire repeated part in INT8 | 743.18 MB | 26.9 |
| 50 MB | 3.2 GB | 6.25 |

A 256 KiB program holds 262 144 one-byte weights if the entire space is allocated to matrices. A 2 TB bank has room for about 7.63 million such programs. Over 64 passes, the network can call at most 64 different programs. The volume of selected weights grows 128-fold compared with the original Micro example, while we still read roughly a thousand times less than the dense network.

The last row of the table has its own reason for being there. If we select 100 million four-bit weights per pass, we get 50 MB. Over 32 passes, we need 1.6 GB; over 64, already 3.2 GB. Even at the RTX 5090's peak bandwidth of 1 792 GB/s, reading 3.2 GB alone takes about 1.79 ms. To fit within a millisecond, we will have to reduce data transfer. For example, we could keep recurring parts of programs on the chip.

## Time Spent Waiting for a Program

In the [Engram experiment with a table with 100 billion parameters in RAM](https://arxiv.org/html/2601.07372v1#S6.SS4) on an H800, Dense-4B throughput fell from 9 031.62 to 8 858.28 tokens/s, and Dense-8B from 6 315.52 to 6 140.02. The losses were about 1.9 and 2.8%. Row addresses are known from the tokens, so some of the transfer can take place while the first layers are working.

When a program chooses the next program itself, some reads will have to happen strictly in sequence. Let us return to the budget of 15 µs per pass. At an effective transfer rate of 40 GB/s, transferring 256 KiB from RAM takes 6.55 µs, excluding the initial latency. If computation and transfer happen sequentially, about 8.45 µs remains for everything else. Transferring 1 MiB already takes 26.2 µs. Even with an idle channel, a program of this size will not fit within the pass budget. I would therefore measure separately how many bytes the program requested, how many had to be fetched from outside, and how long the processor waited specifically for the data it needed to continue working.

## Where to Store the Bank

For a card with 16 GB of video memory, we could reserve 12 GB for rows and give the remaining space to history and working data. Let us take an RTX 5080 and the same 20 GB bank.

If 12 of the bank's 20 GB are on the RTX 5080 and all rows are equally likely, the probability of accessing RAM in each cycle is 40%. Over 32 cycles, that averages 12.8 RAM accesses; over 64 cycles, 25.6. If we place the most frequently used rows in video memory and raise the hit rate to 95%, that leaves 1.6 and 3.2 RAM accesses per token, respectively.

There is a simple test for this cache. First, run an hour of programming queries, then immediately switch to translation. The average hit rate for the day may miss the most unpleasant seconds after the topic changes.

<a id="experiment-15"></a>

### Experiment 15. What Program Size Pays Off

With the same time allowed for an answer, let us compare programs from the size table. A small program can be called more times; a large one can do more in one pass. For each task, we will find the size that yields more correct answers within the allotted time. We will repeat the experiment with the bank in video memory and in RAM.

<a id="experiment-18"></a>

### Experiment 18. Will a Permanent Core Emerge on Its Own?

Let us record program accesses during translation, code writing, and mathematical problem solving. We will compare three modes with the same local memory capacity. In the first, we will pin a shared core on the chip in advance; in the second, we will load the most frequent programs based on previous tasks; in the third, we will allow the cache to change its set of programs during operation. We will see what proportion of programs remains shared when switching activities and how long we have to wait after the switch.

## How Many Tokens Can Be Produced at Once

There is another way to save time. In [Multi-Token Prediction](https://arxiv.org/abs/2404.19737), or MTP, the model learns to predict several upcoming positions at once. In Micro, I would use these predictions as a draft. The main network checks it and accepts the beginning of the sequence up to the first error. The rest has to be prepared again.

Suppose a regular step takes a millisecond. Preparing and checking an entire block, including updating the history, took 1.5 ms. If an average of three tokens can be finalized, that is 2 000 tokens/s. If it is only 1.2 tokens, we are left with 800. To gain speed in this example, we need an average of more than one and a half output tokens per block. I would also account for row reads for continuations that had to be discarded.

## How Long Until the First Token

Fast answer generation is especially useful when the question is short. But what if we first need to read an entire book? Processing the input sequentially at the same rate of a thousand tokens per second would take 8 seconds for 8 thousand tokens, 128 seconds for 128 thousand, and 16 minutes 40 seconds for a million. Cache capacity alone does not solve this problem.

For input text, I would test a mode with fewer passes and parallel reading of independent passages. The measure of success here would be the time to the first answer token while retaining the ability to connect information from different parts of the book.

When I talk about a thousand tokens per second, I would like to know two stopwatch readings. When the first word appeared on the screen, and when I received the entire correct answer. For a short question, 15 microseconds may be decisive; for a long document, it may be what happened long before generation began.


## How Long It Takes to Get the Correct Answer

One network produces 100 tokens per second and finishes within 500 tokens. Another produces a thousand but spends five thousand tokens on the same task. Generation took five seconds in both cases.

But what if the network has already learned to reconcile census results to the same boundaries and has saved the calculation method? Perhaps next time it will immediately check which settlements became part of the city and get by without lengthy intermediate reasoning. Then the speed gain will be accompanied by a reduction in the work itself.

I would start the stopwatch when both systems receive the question and stop it when the answer is complete. This would include reading the task, finding information, transferring it, and performing computations. On one set of tasks, I will compare time under the same quality requirement, retaining incorrect answers as well. Separately, I will calculate the one-time cost of preparing the calculation method and how many times it was reused.

---

[Introduction](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/) · [All Articles](https://talgatiko.github.io/en/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/en/blog/lt-lm-experiments/)

Next — [Can Neural Network Training Be Sped Up Hundreds of Times?](https://talgatiko.github.io/en/blog/lt-lm-training/)
