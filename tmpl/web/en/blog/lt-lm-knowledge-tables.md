---
title: How Much of a Neural Network’s Knowledge Can Be Moved into Tables?
description: An LT-LM investigation into a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-knowledge-tables.md
source_sha256: c3cdf7a43d909361ee2ddd3829ce6b2aeb08829780b464c7258b31e94a637987
approval_sha256: c3cdf7a43d909361ee2ddd3829ce6b2aeb08829780b464c7258b31e94a637987
translation_source_sha256: c3cdf7a43d909361ee2ddd3829ce6b2aeb08829780b464c7258b31e94a637987
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# How Much of a Neural Network’s Knowledge Can Be Moved into Tables?

*LT-LM. What the next generation of neural networks might look like · Article 2*

How long will a language model’s answer quality keep improving if we increase only its memory? In the same DeepSeek paper, I found one graph where quality deteriorates beyond a certain point, and another where improvement continues through the last experiment. In one case, it pays to give the table roughly a quarter of the available parameter budget. In the other, it already accounts for four fifths of the entire model.

For my LT-LM idea, the difference matters. I want expanding its store of knowledge to require nothing more than adding memory to a computer that is already running. I’ll try to work out exactly what grew in these two experiments.

## From a Familiar Word Combination to a New Address

The word “key” appears in expressions such as “piano key,” “answer key,” and “secret key.” The neighboring word alone already tells us a great deal about the expression’s meaning. Could we store in memory in advance what a model has learned about common combinations, and retrieve that information while reading text?

A language model sees text as a sequence of tokens. Several consecutive tokens form an **n-gram**, where n denotes the sequence length. The current token together with the previous one forms a bigram, and together with the two previous ones, a trigram. Token boundaries can also fall inside a word.

In the Qwen and DeepSeek models discussed below, a combination of tokens serves as a memory key. A hash function converts token IDs into a table row number. The row stores a vector of numbers. During training, these numbers change depending on how well the model predicts the continuation of the text. Different combinations can land in the same row. For this reason, several addresses are computed for each n-gram using different hash functions. Even if two combinations collide at one address, the other rows help the model distinguish them.

In [Qwen4](https://github.com/huggingface/transformers/blob/main/src/transformers/models/qwen4_moe/modeling_qwen4_moe.py#L888-L901), the retrieved vectors are combined. The network forms a key and a value from them. Comparing the key with the network’s current state determines how strongly the value will affect subsequent computation. A short convolution also accounts for neighboring positions.

In [DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/inference/model.py), the Engram block does this work. It compares the information retrieved from the table with the model’s internal state at the layer where the memory is installed. Thus, the same token combination can trigger reads from the same rows, while their contribution to the answer depends on the meaning of the entire phrase.

Here is how I picture the difference between selecting a row and using it. If two phrases end with the words “Red Square,” the addresses for this pair will match, given identical tokenization. But one task asks us to plan a route through Moscow, while the other asks us to find the area of a red square in a drawing. While the preceding few words determine where to look, the entire available context helps decide what to do with the result.

```mermaid
flowchart TD
    T["Последние токены"] --> H["Несколько хешей для каждой длины"]
    H --> V["Строки обучаемых таблиц"]
    V --> K["Ключ и значение"]
    S["Состояние сети с учётом контекста"] --> G["Оценить вклад найденного"]
    K --> G
    G --> R["Поправка к состоянию"]
    S --> U["Обновлённое состояние"]
    R --> U
```

## How Many Rows Correspond to Each Text Position

Let’s count how many separate row lookups the architecture specifies for one position. The token vocabulary and conversation history are not included in this count.

| Model | n-gram lengths | Hashes per length | Layers with a table | Rows per position | Components per row | Total components |
|---|---|---:|---:|---:|---:|---:|
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json) | 2, 3 | 8 | 1 | 16 | 128 | 2 048 |
| [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/blob/main/config.json) | 2, 3 | 8 | 1 | 16 | 160 | 2 560 |
| [DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/config.json) | 2, 3, 4 | 8 | 2 | 48 | 256 | 12 288 |

For Qwen, the total dimensionality of the combined representation is divided by the number of hash heads, as described in the [Transformers documentation](https://huggingface.co/docs/transformers/main/model_doc/qwen4_moe). For DeepSeek, the number of rows per layer is directly visible in the [Engram code](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/inference/model.py). Three n-gram lengths and eight hashes give 24 rows. Two layers give 48. The number of bytes depends on the storage format. In BF16, each component requires twice as much space as in INT8.

This is the number of logical reads. Once the text is known, the addresses of all 48 Flash rows for that position are known as well. Selecting the last row does not have to wait until the first has been retrieved. We will encounter this advantage again when we try making each subsequent query depend on the previous result.

## Two Costs of Additional Memory

In a mixture of experts, or MoE, the network has many learned transformations available. It selects only a few of them for each token. The others are idle at that moment. It is tempting to spend some of their parameters on a table.

DeepSeek has two experiments that I would place side by side. In the first, the researchers faced a trade-off. Increasing memory meant reducing the number of experts. In the second, all the experts stayed in place while memory grew.

In the [first experiment](https://arxiv.org/html/2601.07372v1#S3.SS1), the best result came when the table received about 20–25% of the portion of parameters allocated between memory and experts. For a model with roughly 10 billion parameters, prediction error on validation data fell from 1.7248 to 1.7109. As the number of experts was reduced further, the error began to rise again.

In the [second experiment](https://arxiv.org/html/2601.07372v1#S3.SS2), they took a model with roughly 3 billion parameters, of which 568 million were active per token. They added tables containing up to 13 billion parameters. At the upper end of the experiment, memory already accounted for **about 81% of all parameters**. The error kept falling. Both proportions are easy to mistake for answers to the same question, although the first experiment reduced the set of available experts, while the second preserved it in full.

Suppose I have taught a network to multiply numbers. Storing ready-made answers for all ordered pairs of numbers from zero to 999 999 would require a trillion entries. A single multiplication method, however, would also work for numbers I never included in the table. What happens if I give memory the multiplication method itself as well? Then, with each new addition of memory, I could also increase the number of operations available to the network.

In the first experiment, the memory share was calculated relative to the difference between the total and active parameter counts. In the second, I divided 13 billion by the sum of 3 and 13 billion. Even the denominators differ. The second series also preserved the structure of the computational part. This does not imply that we can add empty rows to an already trained network and immediately get a better answer. The researchers trained the models on 100 billion tokens.

## What Improves Besides Memory

In a [separate comparison of Engram-27B and MoE-27B](https://arxiv.org/html/2601.07372v1#S4), each model had 26.7 billion parameters, with 3.8 billion active per token. Both saw 262 billion tokens. In the memory-equipped version, the number of routed experts was reduced from 72 to 55. Here is what surprised me about the results.

| Tasks | Benchmark | Change, percentage points |
|---|---|---:|
| Subject knowledge | MMLU | +3.0 |
| Reasoning | BBH | +5.0 |
| Programming | HumanEval | +3.0 |
| Mathematics | MATH | +2.4 |

If someone had asked me to guess where memory for short combinations would be most useful, I would hardly have started with reasoning. One possible explanation comes from the [authors’ observations of the network’s internal states](https://arxiv.org/html/2601.07372v1#S6.SS1). By their measure of similarity, the representation at Engram’s fifth layer was closest to the representation at roughly the twelfth layer of the ordinary MoE. Perhaps receiving familiar combinations in ready-made form allows the network to reach the part of the work that requires the entire context sooner. I would not yet subtract five from twelve and remove seven layers on the strength of this experiment.

## What Else Can Go into a Row

Some things are already known about ways of writing to memory. In [Youngseong Kim’s paper](https://www.preprints.org/manuscript/202611.3172) and his [wtable-lm project](https://github.com/Kim-Ai-gpu/wtable-lm), a program counts in advance which continuations appeared in the texts and how often. The network learns to use the prepared statistics. In [Titans](https://arxiv.org/abs/2501.00663), the neural memory itself changes while the input sequence is being processed. This makes it possible to retain information about the past beyond the segment currently available to attention.

The difference becomes clear when new text arrives. For a statistical table, the frequencies can be recalculated. For a trainable vector, we need to determine how its components should change to make it useful to the network reading it. Memory that updates during operation raises another question. How long should an entry survive, and who will be able to use it later?

The same memory can be described from two perspectives. From the storage perspective, it is a table of parameters from which we read rows. From the computational perspective, it may be an enormous collection of small, specialized neural networks. The address selects which one joins the computation at that moment.

In [Mixture of a Million Experts](https://arxiv.org/abs/2407.04153), Google DeepMind researchers proposed the PEER layer. Using a composite key, it selects a small group from more than a million tiny experts. In language model experiments, this granularity produced a better trade-off between quality and computation than the dense layers and larger experts used for comparison.

To get a sense of scale, imagine eight million experts with two thousand one-byte weights each. They would occupy 16 GB. If we select 64 different experts over 64 passes, we will have used 0.0008% of them. Fitting a useful transformation into those two thousand weights and learning to find it among millions of others are two different tasks.

## What a Second Query Changes

Imagine that we need to state the population of the capital of the fictional country Alvera. One document says that Taris became the capital; another gives the population of Taris in different years. The question does not contain the city’s name. Can the network retrieve it from memory and use it to find the required number before outputting the word “Taris”?

How many such links can it follow while preparing a single token?

In [End-to-End Memory Networks](https://arxiv.org/abs/1503.08895), researchers already demonstrated the benefit of several sequential accesses to external memory when preparing one answer. In [Huginn](https://arxiv.org/abs/2502.05171), the same language model block runs repeatedly. A network with 3.5 billion parameters was able to improve its results on a number of tasks when given more time for internal computation without outputting intermediate reasoning as text.

In LT-LM, I would make the first lookup token-based, as in Engram. For the second, I would let the network choose between the data already read and a new address computed from its own state. For the same question, we could allow it to think for a few more passes without reading anything at all. That would reveal what we paid for with the extra time: a new piece of information or a chance to reconsider the previous one.

## What 99% Means

Take a billion parameters outside the bank and 100 billion inside it. Memory accounts for 99.01%. In the Micro version, with 30.5 million parameters outside the bank and 20 billion inside it, the share would be 99.85%. Calculating this proportion is easy. It is far more interesting to find out how it affects the cost of a correct answer.

Can we say that the table now stores 99.85% of the knowledge? Simply rearranging the rows is enough to make the network find entirely different information while retaining the same parameter count. I would test which tasks it has learned to solve thanks to the bank. Particularly interesting are those for which new facts were added to the bank after the core had finished training.

I would repeat both DeepSeek experiments with different numbers of passes. If the same small set of transformations can be applied in different orders, perhaps some experts could be removed at a smaller cost to performance. And if memory begins to store the transformations themselves, we will need to count separately how much space we have allocated to information and how much to methods of processing it.

We can start with a much more accessible question. An open model already has a trained table occupying almost 200 GB. What could another network, many times smaller than the original, extract from it?

---

[Introduction](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/) · [All articles](https://talgatiko.github.io/ru/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/ru/blog/lt-lm-experiments/)

Next — [Can We Use DeepSeek’s Knowledge by Creating Our Own Small Neural Network?](https://talgatiko.github.io/ru/blog/lt-lm-deepseek-memory/)
