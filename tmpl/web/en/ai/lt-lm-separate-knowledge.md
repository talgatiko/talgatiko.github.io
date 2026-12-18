---
title: Can a Neural Network’s Knowledge Be Separated from Its Computational Part?
description: An LT-LM investigation into a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-separate-knowledge.md
source_sha256: 681865a00f8d01bb9357946e8621a4dc78f7b980ac562ec461adc79e50f6682e
approval_sha256: 681865a00f8d01bb9357946e8621a4dc78f7b980ac562ec461adc79e50f6682e
translation_source_sha256: 681865a00f8d01bb9357946e8621a4dc78f7b980ac562ec461adc79e50f6682e
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Can a Neural Network’s Knowledge Be Separated from Its Computational Part?

*LT-LM. What the Next Generation of Neural Networks Might Look Like · Article 1*

Suppose I asked a neural network by what percentage my city’s population had grown over ten years. It found 800 thousand people in one census and a million in another, and answered 25%.

It all adds up. Except that five years ago, several settlements were incorporated into the city.

If I remind the neural network of this, it will most likely suggest comparing the population within the same boundaries. What interests me is what would need to happen inside it for it to remember the settlements on its own, find their old population figures, and recalculate the result. And how much computation would that take?

I would like to be able to ask my home computer the same question a year from now, after connecting it to the latest census results. I would like the information about the city’s boundaries, which we once worked so hard to find, to be retained. And I would like to do this without having to replace the entire neural network every time.

In [the article “How Small Can Artificial Intelligence Be If It Has Access to All Knowledge?”](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/), I posed two questions. What is the simplest mechanism capable of reasoning if it has access to all the information it needs? And in what form would it be easiest for that mechanism to receive the information?

Take those same censuses. We could give the network thousands of pages describing city boundaries. We could prepare a table listing which settlements belonged to the city in each year. Or we could teach the network once how to bring two censuses to a common set of boundaries and save that calculation method. Which option would let us use the smallest network and get the right answer faster? In all three cases, it would still have to calculate the percentage growth itself.

## How Many Weights Does It Take to Write a Few Digits?

When a large dense language model answers one person, it uses almost all its weights to generate each token. A token can be a word, part of a word, or several digits. If the weights occupy 20 GB and all of them have to be read from GPU memory at every step, a thousand tokens require 20 TB of reads. Even though the weights themselves have not changed once during the conversation.

Mixture-of-experts models already select a subset of computational blocks for each token. I am interested in how small these subsets can be made. And how much work could be saved if everything needed at each step fit on the processor die itself?

In [“Loop-and-Table LM”](https://talgatiko.github.io/ru/blog/loop-and-table-lm/), I considered a small neural network that passes through the same layers several times and accesses a large table. Now I want to shrink the continuously active part of the network until its weights can stay in GPU registers throughout generation. I called this version **LT-LM Micro**.

There is a simple rationale for this separation. Whatever is needed constantly should be kept close to the computational units. Everything else can be stored in a large memory and called up as needed. There would be room there both for census information and for the part of the neural network that knows how to make data from different years comparable.

When I speak of a small neural network, I mean the size of its continuously active computational part. The total volume of trained parameters in the whole system might even exceed the volume of weights in a large language model of comparable quality.

So I will count separately how many weights belong to the core itself, how many fit in the attached memory, how many distinct parameters participate in solving a particular task, and how many bytes have to be transferred between memory and processor. The same weight can be loaded once and applied dozens of times.

## How One Question Leads to the Next

Let us call the continuously active part of the network the core, and the large table of trainable parameters a bank. The core receives a question and selects an entry. The numbers it reads change the network’s internal state. On the next pass, that state can be used to access a different address, including one in another bank.

```mermaid
flowchart TD
    Q["Вопрос и история разговора"] --> C["Ядро на кристалле"]
    C --> A["Выбор банка и записи"]
    A --> B1[("Переписи населения")]
    A --> B2[("История границ города")]
    A --> B3[("Способы расчёта")]
    B1 --> R["Ядро обновляет состояние"]
    B2 --> R
    B3 --> R
    R --> D{"Можно выдать следующий токен?"}
    D -->|Нужен ещё один проход| C
    D -->|Да| T["Следующий токен"]
    T -->|Ответ продолжается| C
```

In the city example, the network would first find two population figures. Information about boundary changes would tell it which settlements to look for in the old census. Suppose 100 thousand people lived in them at the time. That means 900 thousand people lived within the present-day city boundaries ten years ago. The growth was approximately **11.1%**. The original 25% also makes sense if we are interested in the change in the city’s official population within its boundaries in each year.

I would like the network to work this out before writing the first digit of its answer. It does not have to print the names of the settlements to use them in the next search. Intermediate results can remain as numbers inside the network.

Of course, we are unlikely to find a row in a trainable table that literally says “100 thousand people lived in the settlements.” In the simplest version, it stores a vector of numbers. The network learns what that vector corresponds to and how to use it as it trains together with the table. And if those same numbers are used as the weights of a small neural network, a memory address can also provide a way to process information already found.

## How Much Work Could Be Saved?

In [the Engram study](https://arxiv.org/html/2601.07372v1#S3.SS2), DeepSeek’s developers conducted an interesting experiment. They added increasingly large table-based memory to a model with roughly 3 billion parameters. In the largest version, the table accounted for about 13 billion of the 16 billion parameters. By the end of the experiment, prediction error on held-out data was still falling.

In Engram, addresses can be computed in advance from combinations of neighboring tokens. In my example, the names of the settlements do not appear in the original question at all. Until the network finds out how the city’s boundaries changed, it does not even know what to search for. That is why I am particularly interested in the time between two successive memory accesses.

Imagine a 20 GB bank. While preparing a token, the network makes 64 passes, reading 2 KiB on each pass. Over the whole token, it requests 128 KiB from the bank. How long will these reads take if the address of each next read still has to be determined?

On every pass, it will have to perform computations, exchange results between processor blocks, access the conversation history, and wait for the required row. And repeat all of this 64 times.

On a [GeForce RTX 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/), with a peak memory bandwidth of 1 792 GB/s, a single 20 GB read would take about 11.2 milliseconds. To produce an entire thousand-token answer in about a second, Micro has a millisecond per token. If we allow 40 microseconds for token selection and other work outside the loop, each pass has **15 microseconds** left.

I expect that generation could be accelerated fivefold or more while maintaining comparable answer quality. For a single user, I would test the possibility of a tenfold speedup. We can start with random weights. Can the processor stay within the allotted time if the address of each next read really does depend on the results of the previous one?

## Who Will Release the Next Census?

Suppose we have achieved the required speed. Now the statistical office has published new data. What exactly will I need to download?

I would like to get an updated census bank from it. A local archive could maintain the history of city boundaries. Statistics specialists could release a bank of data-processing methods. On my computer, all three banks should work together with the core already installed, **without retraining it**.

For me, this goal is just as important as speed. If every publisher has to arrange further training with the neural network’s developer to release its own bank, updating these parts of the system independently will be difficult.

[XMemTransfer](https://arxiv.org/abs/2608.17050) succeeded in transferring trained memory between models. In [the third article](https://talgatiko.github.io/en/blog/lt-lm-deepseek-memory/), I will examine the conditions under which this can already be done without additional training.

I would test whether two banks from different publishers could work together this way. I would freeze the core and the reading module. I would give both groups the same format specification, one group the census results, and the other the boundary documents. Then I would ask a question that neither bank could answer on its own.

The case where one group makes a correction is particularly interesting. Suppose the archivists discover that only part of one settlement was incorporated into the city. We update only their bank. Will the answer for our city change? Will the correct answers for neighboring cities remain correct?

## What the Network Could Save on Its Own

There is another participant in this work. Me. Suppose I found a city council resolution in the archive giving the exact date of a boundary change. Today, I can attach it to my question. But six months from now, in a new conversation, I would like to use what my network learned when we worked through that document together.

I propose letting it decide for itself which information to save in a personal bank and how to connect it to what it already knows. I would measure the time it takes to learn new material from the moment it receives a document to the first correct use of the new information in another task. It is here, when adding knowledge to a system already in use, that I see an opportunity to make learning hundreds of times faster.

And if we often have to compare statistics from different years, why shouldn’t the network save the checking method itself? First, it could remember a successful sequence of actions. Then it could try doing the same work in fewer passes. It would be particularly interesting to transfer this skill to another network and see whether it notices a similar error in censuses from an entirely different country.

## What Will Remain on the Die?

If the next transformation can be retrieved from memory, could the rule for choosing the next action be retrieved along with it? One program found boundary information and passed control to a program that searches the old census. That program gathered the numbers and called the calculation program. At what point would we need trained weights belonging to the processor itself?

This is how I arrived at the idea of a stored-program neural processor. In the limiting case, all trained parameters could belong to the banks. What remains on the die during operation would be the programs the processor accesses most often.

I would like to test how far this can go on a very simple task. A few years from now, I will buy a new computer and install a different, faster core. I will connect the latest census and transfer my old personal bank. I will ask how the city’s population has changed over that time.

And see whether the new neural network remembers the settlements.

---

[Introduction](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/) · [All Articles](https://talgatiko.github.io/en/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/en/blog/lt-lm-experiments/)

Next — [How Much of a Neural Network’s Knowledge Can Be Moved into Tables?](https://talgatiko.github.io/en/blog/lt-lm-knowledge-tables/)
