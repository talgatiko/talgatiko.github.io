---
title: Does a Neural Network Need a Neural Network of Its Own?
description: An LT-LM exploration of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-neural-processor.md
source_sha256: bc0d6d2a4a8daa4ef2cd0acdfff02697c0c7d6943013628a6804c9835a6d3e17
approval_sha256: bc0d6d2a4a8daa4ef2cd0acdfff02697c0c7d6943013628a6804c9835a6d3e17
translation_source_sha256: bc0d6d2a4a8daa4ef2cd0acdfff02697c0c7d6943013628a6804c9835a6d3e17
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Does a Neural Network Need a Neural Network of Its Own?

*LT-LM. What the Next Generation of Neural Networks Could Look Like · Article 8*

At first, I wanted to keep a billion continuously active parameters in a language model. Then I estimated how many weights could fit in GPU registers, and one version of LT-LM Micro ended up with 11.6 million reused weights. The vocabulary and projections accounted for another 18.9 million parameters. From the bank, the network selected only the entries it needed on the next pass.

But where should I stop? If a fragment of a neural network can be loaded from memory, what prevents that fragment from deciding for itself which fragment to call next?

In the [introduction](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/), I asked how small a network could be if it knew nothing but could think. Until now, I assumed that it would at least have to learn how to choose its next action and store that ability in its own weights. Now I want to test that assumption too. Could the method of choosing itself be stored in the bank?

## What Kind of Processor Would Such a Network Need?

While I was sizing the core to fit the registers and the number of compute units on a graphics card, the reverse question occurred to me. How should the processor itself be designed if we already know what work it will perform over and over?

I would start with three operations that recur on every pass. Compute units work with weights kept permanently nearby. Small fragments of state move between units. The computation produces an address, and the next row arrives from a large memory. How quickly this cycle closes determines how many times the network can request knowledge in a millisecond.

Part of this problem is already being addressed on existing hardware. In [FlexEngram](https://arxiv.org/abs/2611.37738), the authors distributed data across several memory tiers and overlapped preparation of the table-based correction with the main model's computations. For Qwen3-4B and Llama-3.1-8B-Instruct, they report an average generation throughput increase of 3.15% over a standard Engram implementation. This experiment changed the memory access method while keeping the model itself unchanged.

I would measure how many dependent memory accesses a processor can complete in a millisecond. In such a test, each next address becomes known only after the previous entry has been processed. A processor can transfer terabytes per second yet spend a long time waiting for the few kilobytes without which the computation cannot proceed.

In such a processor, I would want local memory for the loaded core, fast communication between groups of compute units, and hardware support for reading small entries at computed addresses. The core could be replaced when the model is updated, and the bank when the task changes. This would allow the memory of an already operating computing unit to be expanded.

## A Neural Processor with a Stored Program

So far, I have been reducing the number of weights that must remain on the chip at all times. But what if I took this experiment all the way and left the processor with **zero trainable parameters of its own**?

Imagine the city of Taris. Suppose I ask by what percentage the capital's population grew between two censuses. The search has returned two numbers. It is time to perform an arithmetic operation. Where, at that moment, is the part of the neural network that knows how to calculate percentages?

I can put it in the same bank. Moreover, the search results themselves may help determine the next action. If one census counted the city's residents and the other counted the entire metropolitan area, we will have to search for comparable data before dividing one number by the other. What is found in memory determines **which part of the neural network will run next at all**.

In a conventional processor, execution can be tracked through the program counter. In my example, one of the outputs of a neural transformation serves as that address. I will call an entry containing transformation weights and rules for choosing the next action a neural program. The same program can send two questions to different addresses.

```mermaid
flowchart TD
    Q["Вопрос и начальный адрес"] --> A
    subgraph CHIP["На кристалле"]
        A["Выбрать запись по адресу"] --> F["Применить загруженные веса"]
        F --> H["Обновить рабочее состояние"]
        H --> D{"Какое действие выбрала программа?"}
        D -->|Продолжить| N["Адрес следующей программы"]
        N --> A
        H -->|Сохранить до следующего шага| S["Цель и промежуточные результаты"]
        S --> F
    end
    A -->|Запрос| B[("Банки данных и программ")]
    B -->|Веса и параметры перехода| F
    D -->|Выдать результат| T["Токен или несколько токенов"]
    D -.->|Запомнить новое| W["Подготовить запись"]
    W -.-> B
    W --> N
    T -->|Ответ продолжается| A
```

Such a processor has a clearly defined job. It can read memory, multiply and add numbers, apply nonlinear functions, exchange intermediate results, and jump to a computed address. Execution can begin at a known address for the first program. In the limiting case, even the weights for reading input tokens and selecting the output token arrive from memory.

| What we move to the bank | What remains in the executor |
|---|---|
| All experts | Trained attention layers, expert selection, and control of passes |
| The main transformations as well, including attention | A small trainable controller that selects programs |
| Control, input transformations, and output transformations too | Fixed operations, working memory, and startup rules |

In the last option, all trainable parameters belong to the banks. Still, I would leave as much space for weights on the chip as could be justified by reducing transfers. If one program is needed in almost every cycle, why request it again each time? It can be loaded once and kept in registers. Then Micro's continuously active part could emerge from the programs the network uses most often. When the task changes, the composition of this part could change too.

## What Networks with Program Memory Can Already Do

In 2020, Hung Le and his coauthors examined in detail which weights of a controller network could be moved into memory. In [Neural Stored-program Memory, Section 3.2](https://arxiv.org/pdf/1906.08862#page=3), they considered moving two parts of the controller. In the experiment, they moved one. A recurrent network still updated the state, while a separate network selected a transformation from memory to work on the data. On the long copying task, the average number of erroneous bits per sequence in the best models fell from 16.04 to 0.02. On ordinary copying, both completed the task without errors. [Test results on longer sequences](https://arxiv.org/pdf/1906.08862#page=6).

Two years later, in [Neurocoder](https://proceedings.mlr.press/v162/le22b.html), researchers trained a network to assemble the required matrix from parts stored in memory. I was particularly interested in the [experiment with chains of operations](https://proceedings.mlr.press/v162/le22b/le22b.pdf#page=7). During training, a chain contained four tasks; during testing, eight. Neurocoder managed to apply familiar operations in a longer sequence. It was told which operation to perform each time. I would repeat this experiment, giving the network only the initial data and the goal. Could it devise the sequence of actions itself?

In 2026, Hung Le and Svetha Venkatesh applied program memory to sequential fine-tuning of language models. In [ProCL](https://aclanthology.org/2026.findings-emnlp.1048/), they stored small trainable corrections to the model's weights in memory cells. On Qwen3-4B, after a series of updates, average question-answering accuracy was 72.5%, compared with 52.5% for sequential fine-tuning with LoRA. Across six models, the averages were 69.1% and 61.2%. [Table 1](https://aclanthology.org/2026.findings-emnlp.1048.pdf#page=7). After training, the authors merged the corrections and removed dynamic program selection. In Micro, I am interested in keeping it during answer generation.

There are other paths toward such a machine. In [MoEUT](https://arxiv.org/abs/2405.16039), the network repeatedly passes through groups of layers and selects experts. In the [work on self-referential matrices](https://proceedings.mlr.press/v162/irie22b/irie22b.pdf), a matrix computes both a result and signals for changing its own weights. And in the [differentiable Forth interpreter](https://proceedings.mlr.press/v70/bosnjak17a/bosnjak17a.pdf), a developer can specify a program structure with loops and jumps while leaving some operations to be learned.

In these experiments, I found support for individual components of the idea. The question I find most interesting remains open. Can one loaded program hand control to another, that one to a third, and so on until an answer is obtained, if the executor has no trained network of its own to decide what to do next?

## A Single Memory Access Under the Microscope

For the first experiment, two quantities would be enough. Let h denote the working state and a the address. The state holds the initial task and intermediate results. The address points to an entry in shared memory M. At each step, executor F does the following.

```text
P = M[a]
(h, a, stop) = F(h, P)
```

If program P produces a stop signal, the result can be read from the state. Otherwise, the next program is loaded from the new address. How to represent the address is a separate question. An explicit reference to another entry could suit one experiment; computing a key based on the result could suit a second; choosing among several continuations could suit a third.

Suppose memory contains an entry that compares dates. If both censuses were conducted within the same city boundaries, execution can proceed directly to calculating percentages. If an administrative reform took place between the two dates, a list of annexed territories will be needed. The date-comparison program would also be useful in tasks involving neither cities nor censuses. It only needs to return its result in a form the caller understands.

This is precisely what I mean by a universal executor. The system as a whole could still have a trillion trainable parameters. Only the number of weights permanently assigned to the executor itself is zero.

## What Parts Should a Program Be Assembled From?

A 512 × 512 matrix has more than a quarter of a million weights. If every new address requires such a matrix, substantially more data will have to be read from memory than in the Micro example with a two-kilobyte row. But two similar operations could share the same matrix parts.

Another way to save space is also possible. Suppose a matrix is represented as a sum of products of vector pairs, as in [Neurocoder](https://proceedings.mlr.press/v162/le22b.html). To apply one such term to the input, it is enough to compute the dot product of the input and the first vector, then multiply the second vector by the resulting number. For a 512 × 512 matrix and eight pairs, we need to read 8 × 2 × 512 = 8 192 components instead of 262 144, plus eight coefficients. The price of compactness is limiting the matrix rank to eight. For which operations would that be enough?

In this case, there are two different counters. One shows how many memory accesses were needed to gather the parts of a single transformation. The other shows how many such transformations the system performed while solving the task. For the same amount of transferred data, eight requests that can be sent together will have a different cost from eight sequential jumps.

## Where I Would Start

In [Experiment 6](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/), I varied the number of reused weights from 2.9 to 23.2 million. Now I will try to find out which of its own weights the executor can do without if it is allowed to load entire programs from memory.

<a id="experiment-13"></a>

### Experiment 13. How Many Trainable Parameters Should Remain in the Executor?

Let us continue Experiment 6. First, we will move specialized transformations into the bank, then attention and program selection, and finally the input and output weights. In the last version, we will fix the executor's set of operations and its initial address. We will verify that all trainable arrays are indeed part of the bank. At each stage, we will measure quality, the number of accesses, and the time to a correct answer. The weights of a program loaded once and never subsequently evicted from the chip will count toward occupied local memory.

<a id="experiment-14"></a>

### Experiment 14. Can a Program Choose the Next One Itself?

We will start with chains of four and eight tasks, following Neurocoder's example. First, we will reproduce the version in which the required operation is specified. Then we will provide tasks whose order can be inferred from the data. For example, an order number must be used to find a product, the product code to find a supplier, the supplier to find a warehouse, and then the earliest of several deliveries must be selected. We will vary the links and the order of entries so that a fixed sequence of addresses cannot be learned.

We will compare a separate trainable controller with a version in which the current program computes the next address and the stop signal. We will train both systems on short chains. On longer ones, we will check the answer, the first incorrect jump, and the number of unnecessary steps. Separately, we will provide cases where, after the same initial steps, the value found determines whether to continue searching or return the answer immediately.

<a id="experiment-17"></a>

### Experiment 17. A Whole Matrix or Shared Components?

We will give one network complete matrices and the other a library of vector pairs. Different programs will be allowed to use the same pairs. We will check how many components are needed to maintain the previous quality, how often they can be reused, and how much time selection and application take. Multiple reads used to assemble a single transformation will be counted separately from the number of network passes.

<a id="experiment-12"></a>

### Experiment 12. How to Choose the Processor Architecture

First, we will measure the time spent on each part of a single pass on a GPU. We will separately account for computation, state exchange between units, address generation, waiting for the last fragment of a row, and synchronization. We will record access sequences for short questions and tasks that require linking several facts.

We will build a processor model from these data. We will check whether it reproduces timings on the familiar graphics card for tasks that were not used during calibration. Then we will vary the amount of local SRAM, the number of compute units, external memory latency, entry size, and the number of independent chains. Separately, we will compare address computation by a program with address computation by a dedicated hardware unit.

For a single chain, we will measure how many dependent reads, including processing their results, can be completed in a millisecond. For many clients, we will measure total tokens per second and the 95th percentile of inter-token latency. We will select configurations in which additional local memory provides a greater benefit than increasing the number of compute units by the same chip area. This comparison will require an area estimate for both options using the same manufacturing process.

## What Will Be in the Registers After an Hour of Work?

Suppose half of all accesses went to the same few programs. My first step would be to keep them on the chip. Then I would switch activities. We spent an hour writing code, and now we are translating a book. Which programs had to be unloaded? Which remained? And what will recur a week later on an entirely different set of questions?

This could be a way to discover the continuously active part of the network experimentally. If different people end up with different sets of weights in their registers, each will effectively have developed a computational core of their own. If almost everyone retains the same programs, we will finally know which work deserves permanent space on the chip.

---

[Introduction](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/) · [All Articles](https://talgatiko.github.io/ru/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/ru/blog/lt-lm-experiments/)

Next — [Banks of Knowledge and Intellectual Abilities as an Industry in Their Own Right](https://talgatiko.github.io/ru/blog/lt-lm-knowledge-banks/)
