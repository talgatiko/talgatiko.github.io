---
title: Can we use DeepSeek’s knowledge by building our own small neural network?
description: An LT-LM study of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-deepseek-memory.md
source_sha256: c863b013837d1f71401c8f97c573f2ccc2e50b4ddbcd15bbb5a56f75644872d2
approval_sha256: c863b013837d1f71401c8f97c573f2ccc2e50b4ddbcd15bbb5a56f75644872d2
translation_source_sha256: c863b013837d1f71401c8f97c573f2ccc2e50b4ddbcd15bbb5a56f75644872d2
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Can we use DeepSeek’s knowledge by building our own small neural network?

*LT-LM. What the next generation of neural networks could look like · Article 3*

I would suggest starting with an experiment for which the developers of DeepSeek may already have done the most expensive part of the work. They trained a language model together with large tables. The weights have been published. What happens if we take just those tables and try to teach a completely different network to use them?

[DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) has two Engram tables suitable for this experiment. They account for almost 197 billion parameters.

For the experiment, let us use a **dense multi-pass model with about 3 billion parameters**. We can sketch its general design using Flash as a template. We will retain its context handling and table access method. In place of many large experts, we will use a small dense block and let the network pass through it several times. We will leave the tables themselves unchanged for the duration of the experiment.

To succeed, the student does not have to match the teacher in every respect. I would be satisfied with a more modest result. Given the same training, the small network with the real tables should consistently outperform the same network without them and run fast enough to work without calling DeepSeek.

Suppose the experiment succeeds. I would then keep the same tables and gradually shrink the student. At what size would it stop retrieving information from memory that the previous version used reliably? This would let us investigate the minimum network size using the same store of knowledge.

## What has already been transferred between models

In the [XMemTransfer](https://github.com/OLAResearch/XMemTransfer) project, researchers trained an Engram-style table with one model, froze its contents, and connected it to another. On the receiving side, they trained a small read module. In the [first version of the paper](https://arxiv.org/html/2608.17050v1), the authors described nine combinations. The memory sources were Pythia-160M and two Qwen3.5 models; the recipients were Pythia-410M, Qwen3.5-4B, and TinyLlama-1.1B.

I would highlight two findings from the [updated version’s results](https://arxiv.org/abs/2608.17050). Disrupting the addressing or replacing the trained contents reduced the benefit of memory. And even with the correct entries, the result depended on how well the read module was aligned with the receiving network. This means we should test both the bank and the way it is connected.

The same paper includes a case that matters to me. When the existing read module was compatible with the receiving network, it provided a benefit without additional tuning. When preparing the experiment, I would retain this option as a separate check.

There are two stages here. First, we teach the core to read a ready-made DeepSeek bank. Then we freeze the core together with the read module and connect another compatible bank that it has not seen before. The first experiment will show whether we can use another model’s memory. Only the second will test whether banks can be distributed separately.

## Why I chose Flash

Engram tables are convenient to separate from the rest of the network. For each text position, we know which token combinations will be needed. Row indices are calculated from the identifiers of two, three, and four adjacent tokens. Eight hashing methods are used for each length. A match at one address does not imply a match at the others. Two layers access different tables.

This choice has another advantage. Before the first training step, we can give two programs the same phrase and establish exactly what they retrieved from memory. Even if we do not know what the individual numbers mean, any discrepancy in the addresses will be immediately visible.

## How to set up the experiment

I would first test the principle in a small artificial world. Then I would move on to Flash’s tables. I would leave the strictest test until last: connecting several banks the student has never seen at the same time. The experiment numbers correspond to the [overall research program](https://talgatiko.github.io/en/blog/lt-lm-experiments/).

<a id="experiment-2"></a>

### Experiment 2. Can a bank give a frozen network a new fact?

For the initial training, a 64–256 MiB bank is enough to start with. We will create a world of fictional countries, cities, and events. Before freezing, the network will see examples of behavior and relationships involving one set of entities. After freezing, we will generate a new set. The training documents will contain only individual pieces of information. They will not contain ready-made answers to the test questions.

We will test a single fact, a connection between two facts, and chains of four and eight links in turn. For each set, we will ask the same questions with the correct bank, without it, with shuffled rows, and with a bank from another fictional world. We can keep the names in the two worlds but change the capitals. This makes it particularly easy to see whether the answer follows the connected memory.

For the pilot, we can use 1 000 test questions for each chain length and three independent training runs. We will measure the proportion of exact answers, robustness to paraphrasing, and the difference between the correct bank and a bank from another world. We will save answers to individual questions so that versions can be compared in pairs.

This experiment offers a particularly useful pair of test questions. Let Alvera’s capital be Taris in one world and Levan in the other. We will leave both cities’ populations unchanged. We will ask how many people live in the capital. If, after the bank is switched, the network names a different capital but repeats the previous population, it has made it only halfway.

<a id="experiment-10"></a>

### Experiment 10. A dense network with DeepSeek banks

**What we transfer.** In the [DeepSeek-V4.1-Flash configuration](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/raw/main/config.json), the Engram tables are installed at layers with indices 1 and 14. One contains 384 006 168 rows, the other 384 016 682. Each row contains 256 FP8 values. According to the [Engram implementation](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/raw/main/inference/model.py), reading also uses scaling factors.

| What we count | Result |
|---|---:|
| Rows in the two tables | 768 022 850 |
| Table parameters | 196 613 849 600 |
| Size of FP8 weights without scaling factors or alignment | 196.61 GB |
| Rows selected per text position | 2 × 3 × 8 = 48 |
| Payload of these rows before unpacking | 12 288 bytes, or 12 KiB |

The student’s 3 billion parameters will include its own trainable layers and transformations for working with memory. We count the tables separately. In this configuration, the bank can be stored in RAM, while the network, context cache, and selected rows reside in GPU memory. This experiment does not require placing all repeatedly used weights in registers.

**How to verify the transfer.** We will retain Flash’s tokenizer, [token identifier transformation and n-gram hashing](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/raw/main/inference/engram.py), row order, and scaling factors. On a fixed set of texts, we will compare the addresses and reconstructed vectors from both tables against the original implementation. This will let us detect reading errors before training begins.

I would make sure the checks cover document beginnings, short phrases, spaces, digits, letter case, and words that split into several tokens. An error at one position can also corrupt subsequent combinations. We will set the comparison tolerance for unpacked numbers in advance and require matching addresses in every case.

**How to build the student.** We will use Flash’s text component as a template. We will retain attention to the preceding context and two memory connection points, replace the expert layers with dense ones, and repeat the shared block several times. At each connection point, a trainable projection converts the retrieved vectors into the student’s representation. The network’s current state will determine how much of the result to add to the activations. We will compare one, two, and four passes using the same weights for the repeated block.

In standard Engram, addresses depend on tokens. As long as the position stays the same, we can select 48 rows once, keep them on the GPU, and determine their contribution anew on every pass. Reusing these vectors requires no further reads from RAM. Looking up a different entry based on Micro’s intermediate state is tested separately in [experiments 3 and 4](https://talgatiko.github.io/en/blog/lt-lm-gpu-registers/).

## DeepSeek’s four roles

I take from Flash a template for context handling, ready-made tables, worked examples for the student, and help analyzing answers. In the diagram, dashed lines show the teacher’s work, which ends before the network is used independently.

```mermaid
flowchart TD
    D["DeepSeek Flash"] --> B[("Две неизменные таблицы Engram")]
    D -.-> E["Примеры и объяснения"]
    E -.-> L["Обучение ученика"]
    L --> S["Плотный блок ученика"]
    X["Текст"] --> T["Токенизатор Flash"]
    T --> S
    T --> H["Адреса сочетаний токенов"]
    H --> B
    B --> R["Модуль чтения ученика"]
    R --> S
    S -->|Повторный проход| S
    S --> Y["Ответ ученика"]
    Y --> C["Тесты и сверка с документами"]
    D -.-> C
```

If the teacher has shown a ready-made answer to a test problem, we can no longer tell where the student got it. I would therefore split the materials by topic before preparing the lessons, record the exact contents of each dataset, and give every student variant the same examples.

**How to separate the benefit of memory from the teacher’s work.** DeepSeek will prepare the same worked examples and explanations for all variants. We freeze the tables during training. We compare models with the same number of training tokens, the same depth, and comparable numbers of trainable parameters.

| Variant | What we test |
|---|---|
| Student without Engram | What training on DeepSeek’s examples provides on its own |
| Only the first table, then only the second | The contribution of each table |
| Both original tables | Whether using them together helps |
| Both tables with rows shuffled in advance | How much is gained simply from being able to distinguish n-grams when their association with the trained vectors has been destroyed |

We will also disable memory in an already trained student and repeat the evaluation. This test will show its dependence on the bank. Comparison with a separately trained variant without Engram will show whether that dependence brought any benefit.

**How to evaluate the result.** We will hold out entire topics and documents until evaluation. For questions with a single unambiguous answer, we will measure accuracy; for programs, the proportion of tests passed. We will give DeepSeek answers to open-ended questions in random order, without model names. We will cross-check some of the assessments against the source materials. We will save results for each task and repeat training with several initial sets of weights.

The first success criterion is a consistent advantage for the real tables over students without tables and with shuffled rows on new tasks. The second is the speed of the student’s independent operation. On the same hardware, we will measure time to first token, generation speed, the volume of RAM reads, and time to a correct answer for the student with banks, without them, and for the original Flash. We account separately for the teacher’s runtime when preparing examples.

## What if the results are almost the same?

In the version of the Alvera experiment where the network selects the address itself, we can point it to the required row. If the correct and shuffled banks produce similar answers, we need to find out whether the model uses memory at all. If the correct address sharply improves the answer, it makes sense to work on retrieval. If increasing the number of passes improves the result only when the same row is read repeatedly, we can reduce the number of requests.

With Flash, the addresses are already determined. Here, I would first examine the read module’s output. Suppose replacing the table changes the retrieved vectors, while the module’s contribution to the state remains close to zero. Before increasing the model’s size, we should then find out why it learned to bypass this input.

The opposite case is also possible. Disabling the tables reduces accuracy, but a network trained from scratch without them solves the same tasks just as well. A dependence has emerged, but there is no benefit for the user yet. This is precisely why we need the second student.

<a id="experiment-7"></a>

### Experiment 7. How to keep cores and banks compatible

We will freeze the core, tokenizer, and read module before preparing the test banks. We will give two independent groups the same format specification and different materials. The first will release a bank of library documentation with rules for migrating between versions. The second will prepare a company bank listing the versions installed on specific servers. We will choose the combinations of servers and versions after freezing the core.

The network’s task is to propose a working replacement for an obsolete function for a given server. We will test four modes: without banks, with each bank separately, and with both together. Then we will update only the list of installed versions and repeat the tests. The code must pass validation on the corresponding library version. For servers unaffected by the update, we will check that the previous solutions still work.

We will not train the core or the read module at any stage of connecting the banks. We will compare checksums of their weights before and after the test. If a new bank requires tuning, we will measure its cost separately. We will not count that result as connecting a ready-made product.

We will repeat the experiment with another version of the core and the same releases of both banks. Then we will test a core of a different width while keeping the row format unchanged.

## What I would like to get from the first joint effort

To reproduce the experiment, it would help to have a small set of texts with reference addresses, a program for reading the two tables, the students’ weights, and every variant’s answers to each task. A group unable to repeat DeepSeek’s training could then test its own reading method on the same data.

To begin with, it is enough for one small network to benefit from the large memory already available. And once a new bank can be connected to the same network without changing its weights, the bank’s developer will have the opportunity to release it independently.

---

[Introduction](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/) · [All articles](https://talgatiko.github.io/en/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/en/blog/lt-lm-experiments/)

Next — [A neural network that fits in GPU registers](https://talgatiko.github.io/en/blog/lt-lm-gpu-registers/)
