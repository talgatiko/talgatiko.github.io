---
title: Can neural network training be sped up hundreds of times?
description: An LT-LM study of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-training.md
source_sha256: 7b1ae45850b499e203c4180b8711cb3a5931b1bc862ac01f06f23ef665d4d085
approval_sha256: 7b1ae45850b499e203c4180b8711cb3a5931b1bc862ac01f06f23ef665d4d085
translation_source_sha256: 7b1ae45850b499e203c4180b8711cb3a5931b1bc862ac01f06f23ef665d4d085
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Can neural network training be sped up hundreds of times?

*LT-LM. What the next generation of neural networks could look like · Article 6*

One line of documentation has changed. A function that used to accept time in seconds now expects milliseconds. How long will it take before my neural network starts writing programs correctly for the new version of the library? And will it be able to fix an old program tomorrow that still needs seconds?

This question involves three different timescales that interest me. How long did the initial training take, how long will it take to prepare a bank containing all the documentation, and how quickly can a single change be learned? My hypothesis about a speedup of hundreds of times concerns the last task. For the first two, I suggest calculating the amount of work first.

In LT-LM Micro, the same small network processes the state several times, selecting one entry from a large bank each time. In the calculation example, 84 blocks with 138 240 weights each give 11 612 160 repeatedly used parameters. The vocabulary and projections add another 18 874 368. A bank row contains 2 048 numbers. We will need these quantities when we move from the number of passes to hours of work.

## How to train the core to work with new knowledge

At the start of training, the core and the table form a single network. The next-token prediction error provides a shared signal for adjusting both the computations and the contents of the selected rows. We do not know in advance exactly where a learned fact will end up.

What happens if a new country appears after training? Even an unfamiliar name can be split by the tokenizer into already known tokens. The same address calculation rule applies to every combination of these tokens as to familiar names. When we train the bank on new documents, the network will be able to access the updated rows using the same rule.

I suggest starting with precisely this general method of access through n-grams. A harder task arises when the question and the document use different wording. Subsequent queries based on the network state and associative links will help here. We can also test other search algorithms on the same set of questions.

In the bank expansion experiment, I want to freeze the core weights temporarily. This will show what new capabilities come from updating the bank alone.

```mermaid
flowchart TD
    c["Небольшой корпус · язык, поведение, задачи, факты"] --> joint["Совместное обучение ядра и малого банка"]
    joint --> test{"Поведение устойчиво на новых заданиях?"}
    test -->|Нет| joint
    test -->|Да| freeze["Зафиксировать сеть и сохранить банк"]
    freeze --> same["Копия прежнего размера"]
    freeze --> grow["Расширенная копия с сохранением адресов"]
    same --> train["Одинаковые новые материалы и число шагов"]
    grow --> train
    train --> compare["Сравнить новые знания, прежние ответы и затраты"]
    compare -->|Следующая ступень| freeze
    compare --> domains["Отдельные банки для разных областей"]
```

**Behavior first.** Educational texts, instructions, dialogues, program code, problems with solutions, and a limited set of verifiable facts will suit the first stage. Examples where the answer must be assembled from information in different documents will be especially useful. We will hold back some topics entirely until the network is frozen.

**Then, the point at which to freeze it.** We will choose tasks and success thresholds in advance. The model must follow instructions, recognize a fact expressed in different wording, connect several pieces of information, and retain these abilities across several consecutive evaluations. Disabling the bank and shuffling its rows will help establish whether the network uses the memory.

**Expanding the bank.** Doubling the bank is a convenient way to test the principle itself. If the address is calculated as the remainder of the hash divided by the number of rows B, we will also copy each row i to i+B. With division by 2B, a query will reach either the original row or its exact copy. We will check answers before expansion, immediately afterward, and after training on new materials. How many copies will develop their own specialization, and will the original core be able to use the additional memory?

**Then, interchangeable banks.** From a single saved version, we can develop a bank of scientific publications and a bank of software documentation. We will first test them with the same frozen network.

## Can the core itself be updated?

Imagine that we have improved the network's ability to follow complex instructions using programming examples. We will connect the updated core to the original bank of scientific publications, which was not used during fine-tuning. Will the network still be able to find the information it needs there, and will it perform tasks based on these publications more accurately? This will test whether we managed to improve behavior independently of the bank's contents.

## A large model as a teacher

We can use a large language model to train Micro. We will give it documents about the fictional country of Alvera and ask it to create questions whose answers require comparing two sources. For each question, it should identify supporting passages and suggest several phrasings. We can use these examples to teach the core to connect information, then compare the answers with the original documents.

To test knowledge transfer, we will keep some countries outside the teacher's work. After freezing the core, we will add only documents about these countries to the bank. If the network handles new questions, we will be able to assess what it learned from the teacher's examples and what it drew from the new entries.

## Weight precision and address stability

Rounding can also change the address of the next read. During training, we can store the master weights at higher precision and gradually introduce simulated INT8 into the forward pass. When comparing with BF16, we should record the cycle number at which the addresses first diverge and separately test the effect of the control block's precision.

## Checks before a large run

Let us return to the [Alvera experiment](https://talgatiko.github.io/ru/blog/lt-lm-deepseek-memory/). After each stage of bank expansion, we will check whether the network learned about the relocation of the capital while retaining its ability to answer questions about the former capital and the populations of both cities.

<a id="experiment-5"></a>

### Experiment 5. What each additional gigabyte contributes

Save the initial state. Double one copy of the bank and leave another unchanged. Give both the same new documents in the same order. In a third version, allow the network's own weights to change as well.

After each stage, measure performance on new and old facts, instruction following, general task solving, training time, and memory usage. Then check whether the effect holds on real texts—for example, documentation for a new software version released after the original network was prepared.

If the larger bank helps only up to a certain size, repeat the experiment with a different row selection method, then with a larger core. This can distinguish two causes of saturation. Perhaps the model cannot find the right row. Perhaps it finds it but can no longer process the information it receives. To separate these cases, it helps to give it a known correct address once.

<a id="experiment-16"></a>

### Experiment 16. How depth changes the balance between memory and computation

We will use [two Engram experiments](https://arxiv.org/html/2601.07372v1#S3) as a model and test their idea with 1, 4, 16, and 64 passes. In the first series, we will divide the same parameter budget between data vectors and programs. In the second, we will keep the set of programs and increase the data memory. We will plot an error curve for each depth. Then we will compare configurations with the same number of operations per answer. I want to find out whether repeatedly applying learned transformations can increase the benefit of additional memory.

## Where the speed difference comes from

In joint training, we calculate a layer's output, propagate the error to its input, and calculate adjustments to its weights. When layers are frozen, we can skip the last step for them. But to change a row that the network read at the very beginning, we still have to determine how it affected the final result.

## A calculation for training on a billion tokens

I state bank sizes by their size after conversion to INT8. Let us take a 20 GB bank. During training, the FP32 master copy occupies about 80 GB. One FP32 accumulator per row requires another 39.06 MB. This kind of [row-wise AdaGrad is supported in FBGEMM](https://docs.pytorch.org/FBGEMM/fbgemm_gpu/python-api/tbe_ops_training.html). That makes 80.04 GB before accounting for activations, buffers, and the network's own parameters. A separate full array of bank gradients is unnecessary if updates to the selected rows are accumulated.

For GeForce, the calculation assumes 128 GB of RAM, with the bank's master copy on the CPU. The graphics card receives selected BF16 vectors and returns BF16 gradients. Each selected parameter entails 4 bytes of PCIe transfer and 12 bytes of RAM access to supply, reread, and write FP32 values. On a single B200, the bank can be updated in HBM. The same 12 bytes per parameter are counted for it, without CPU transfers.

Over N passes, each input token entails P = 11 612 160 × N + 18 874 368 weight applications in the main matrices and D = 2 048 × N retrieved table components. Joint training is assumed to require 6P operations, while training the bank with a frozen network requires approximately 4P. The error still has to be propagated through the layers to update entries read on early passes.

The scenario assumes effective matrix computation throughput of 10, 20, and 80 TFLOP/s for the RTX 5080, RTX 5090, and B200, respectively. For GeForce, the assumed rates are 20 GB/s over PCIe and 60 GB/s for processing rows in RAM; for the B200, 500 GB/s in HBM. These are input assumptions that can be used to recalculate the table after the first measurement. Computation and transfer times are added together. Repeated reads of the same row are counted separately.

- For GeForce, time per token in seconds is kP/F + D × (4/(20 × 10⁹) + 12/(60 × 10⁹)).
- For the B200, it is kP/F + 12D/(500 × 10⁹).
- F is effective throughput in operations per second, and k is 6 or 4. Time per billion tokens in hours is obtained by multiplying by 10⁹/3 600.

| Single card | Passes | Joint training, tokens/s | Joint training, h | Bank only, tokens/s | Bank only, h |
|---|---:|---:|---:|---:|---:|
| RTX 5080 | 32 | 3 839 | 72.4 | 5 482 | 50.7 |
| RTX 5090 | 32 | 6 976 | 39.8 | 9 587 | 29.0 |
| B200 | 32 | 32 407 | 8.6 | 47 402 | 5.9 |
| RTX 5080 | 64 | 1 962 | 141.6 | 2 799 | 99.2 |
| RTX 5090 | 64 | 3 558 | 78.1 | 4 882 | 56.9 |
| B200 | 64 | 16 584 | 16.7 | 24 243 | 11.5 |

A billion tokens serves as a unit of comparison here. The learning curve will show how much material is needed to reach the desired quality. The table assumes that many independent texts can be processed simultaneously. The KV for the current position becomes available only after the final pass. Because of this, neighboring positions in the same text cannot be freely combined into a conventional parallel batch. The time spent initiating CPU transfers, sorting updates, and recomputing activations needs to be measured separately. With a small batch, these costs may determine the entire duration.

For the same number of tokens, a dense network with 20 billion parameters will require approximately 120 billion main training operations per token. For Micro, the figure is 2.34 billion with 32 passes and 4.57 billion with 64. The difference in matrix computation is about 51-fold and 26-fold. Large dense matrices have an advantage in how efficiently they utilize the accelerator. For an economic comparison, what matters is the cost of reaching a specified quality, including failed updates and retraining.

With 64 passes on an RTX 5090, training the bank alone instead of joint training reduces the time per billion tokens from 78.1 to 56.9 hours. That is a 1.37-fold speedup. We will compare direct writing of new information with both methods in experiment 9.

## How long will it take to train a 2 TB bank?

Let us start with one billion tokens. With 64 passes, the network will access memory 64 billion times. For a bank of S bytes, the average number of accesses per row is 64 billion × 2 048 / S. In a small bank, each row will receive thousands of accesses; in a large one, tens.

For training, let us take a server with eight RTX 5090 cards and 3 TiB of RAM. Each card processes its own batch of texts, while the bank's master copy is shared. We will retain 20 TFLOP/s of effective throughput and 20 GB/s of transfers per card. For working with rows in RAM, we will assume 240 GB/s for the entire server. This is four times the rate assumed for a single card, although the number of cards has increased eightfold.

We will substitute 160 TFLOP/s, 160 GB/s over PCIe, and 240 GB/s for RAM into the GeForce formula. With 64 passes, joint training gives about **26 037 tokens/s**, while updating only the bank with a frozen core gives **34 624 tokens/s**. A billion tokens will take **10.7 and 8.0 hours**, respectively. This total does not include time spent synchronizing core replicas and coordinating simultaneous updates to the same row. As long as these access rates hold, increasing the bank does not change the time required to process the same text.

But if I want each row to receive, on average, as many accesses as in twenty gigabytes over a billion tokens, I will also have to increase the training volume.

| INT8 bank | Rows, million | Accesses per row over 1 billion tokens | Tokens for the same average number of accesses | Joint training, days | Bank only, days |
|---|---:|---:|---:|---:|---:|
| 20 GB | 9.77 | 6 554 | 1 billion | 0.44 | 0.33 |
| 100 GB | 48.83 | 1 311 | 5 billion | 2.22 | 1.67 |
| 500 GB | 244.14 | 262 | 25 billion | 11.1 | 8.4 |
| 1 TB | 488.28 | 131 | 50 billion | 22.2 | 16.7 |
| 2 TB | 976.56 | 66 | 100 billion | 44.5 | 33.4 |

Training will require more RAM. The FP32 master copy for a 500 GB bank occupies 2 TB and fits on the described server with 3 TiB of RAM. Banks of 1 and 2 TB will require 4 and 8 TB, respectively, for the FP32 weights alone. We will add about 1.95 and 3.91 GB for row-wise accumulators and leave room for working buffers. The last two rows of the table assume a server with expanded memory and the same effective access rate.

The average number of accesses is useful for estimating the scale of the work. It does not show how many entries received no updates at all. The same address may occur a thousand times in one batch, yet there will be just one update after the gradients are summed. So, alongside training time, I want to see the distribution of accesses across rows and the proportion of new facts the network has learned to use.

This is where the network writing entries on its own becomes especially interesting. Suppose documentation for one new library is added to a 2 TB bank. How many entries will need to change before the network starts using that library correctly? The answer determines whether the cost of an update will depend on the amount of new information or whether we will have to train a substantial part of the system again.

## When the network writes entries itself

In the [article on table memory](https://talgatiko.github.io/ru/blog/lt-lm-knowledge-tables/), I examined how memory changes when new text appears. Let us return to the documentation. For the network to call the function correctly tomorrow, is reading the notice about the change in time units once today enough?

In Micro, I want to teach the core to determine what information to save, what area it belongs to, and how to find it later, even if the question is worded very differently. Will it be possible to create a few useful entries after reading a document and save on presenting the text repeatedly and recalculating weights?

<a id="experiment-9"></a>

### Experiment 9. Can the network populate several banks on its own?

We will give the same network two projects with different requirements. In the first, the library has been updated; in the second, the old version has been retained. After it has read the documents, we will clear the conversation history and ask it to fix the same bug in both projects. Then we will change the requirement for only one of them.

We will compare three ways to learn the change. In the first case, we will fine-tune the entire model; in the second, update only the bank using gradients; in the third, let the core write new information itself as it reads. For each method, we will measure the time to the first successful solution, the number of changed rows, the volume of transferred data, and the proportion of tasks in which fixing one project harmed the other. We will check the result on new code examples after restarting the system.

Suppose preparing and verifying the update through conventional fine-tuning takes an hour. For a hundredfold gain, direct writing together with verification is allotted 36 seconds. The clock starts when both systems receive the document. Success is the first moment after which the solution passes held-out tests for both the old and the new version. If damaged entries have to be repaired, those minutes count too.

For a developer, what happens on the hundredth update is especially important. If the bank has to be retrained after every tenth write, I would include that work in the total time for the entire series.

If a task recurs often, I would ask the network to save a successful sequence of operations and try replacing it with a single compact transformation.

<a id="experiment-20"></a>

### Experiment 20. Can the network reduce its own workload?

We will choose a sequence of operations that recurs frequently across different tasks. We will allow the network to save it as a separate program and check the result on new data. Then we will change one of the original rules. Will the network be able to identify which saved program has become outdated and replace it while preserving the others? We will calculate how many uses it takes for the time saved to cover creating, checking, and updating the program.

## What a positive result would mean

When I return to the library a month later, I will give the network two projects. The calling code will be identical, but the dependency versions will differ. If it multiplies the time by a thousand only where this is actually required, we can stop the stopwatch. If a single entry was enough for this, it will be useful to find out how many other projects benefited from it.

---

[Introduction](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/) · [All articles](https://talgatiko.github.io/ru/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/ru/blog/lt-lm-experiments/)

Next — [Terabytes of knowledge and hundreds of users. An artificial intelligence server](https://talgatiko.github.io/ru/blog/lt-lm-multiclient-server/)
