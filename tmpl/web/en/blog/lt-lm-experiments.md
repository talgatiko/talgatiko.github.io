---
title: How to Test the LT-LM Hypothesis
description: LT-LM research into a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-experiments.md
source_sha256: 9539a1066dcb9c04786dc13d9385ac10ff2441f8a05aee47a485533256800271
approval_sha256: 9539a1066dcb9c04786dc13d9385ac10ff2441f8a05aee47a485533256800271
translation_source_sha256: 9539a1066dcb9c04786dc13d9385ac10ff2441f8a05aee47a485533256800271
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# How to Test the LT-LM Hypothesis

*Appendix to the [series of nine articles](https://talgatiko.github.io/ru/blog/lt-lm-series/)*

In the [original problem statement](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/), a small network has access to all the necessary information except a ready-made solution. We need to determine which form of knowledge representation would let it produce an answer of comparable quality in less time.

The first twenty experiments test individual parts of this idea. Their numbers let readers find the description of each experiment regardless of the order in which they read the articles. To begin with, I would investigate in parallel whether the GPU can complete the required number of passes in a millisecond (experiment 1) and whether the network can connect two new facts after the core has been frozen (experiment 2).

| No. | What we are testing | Article |
|---:|---|---|
| 1 | [Whether weights remain in registers](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/#experiment-1) | 4 |
| 2 | [Whether a bank can convey a new fact to a frozen network](https://talgatiko.github.io/ru/blog/lt-lm-deepseek-memory/#experiment-2) | 3 |
| 3 | [How the network selects a row](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/#experiment-3) | 4 |
| 4 | [What additional passes contribute](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/#experiment-4) | 4 |
| 5 | [What each additional gigabyte contributes](https://talgatiko.github.io/ru/blog/lt-lm-training/#experiment-5) | 6 |
| 6 | [How far the core can be reduced](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/#experiment-6) | 4 |
| 7 | [How to keep cores and banks compatible](https://talgatiko.github.io/ru/blog/lt-lm-deepseek-memory/#experiment-7) | 3 |
| 8 | [What work to assign to a row and when to end the search](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/#experiment-8) | 4 |
| 9 | [Whether the network can populate several banks on its own](https://talgatiko.github.io/ru/blog/lt-lm-training/#experiment-9) | 6 |
| 10 | [A dense network with DeepSeek banks](https://talgatiko.github.io/ru/blog/lt-lm-deepseek-memory/#experiment-10) | 3 |
| 11 | [Whether entries retain their meaning after the core is replaced](https://talgatiko.github.io/ru/blog/lt-lm-knowledge-banks/#experiment-11) | 9 |
| 12 | [How to choose the processor architecture](https://talgatiko.github.io/ru/blog/lt-lm-neural-processor/#experiment-12) | 8 |
| 13 | [How many trainable parameters the executor should retain](https://talgatiko.github.io/ru/blog/lt-lm-neural-processor/#experiment-13) | 8 |
| 14 | [Whether a program can select the next program itself](https://talgatiko.github.io/ru/blog/lt-lm-neural-processor/#experiment-14) | 8 |
| 15 | [What program size pays off](https://talgatiko.github.io/ru/blog/lt-lm-home-speed/#experiment-15) | 5 |
| 16 | [How depth changes the balance between memory and computation](https://talgatiko.github.io/ru/blog/lt-lm-training/#experiment-16) | 6 |
| 17 | [A whole matrix or shared components](https://talgatiko.github.io/ru/blog/lt-lm-neural-processor/#experiment-17) | 8 |
| 18 | [Whether a permanent core will emerge on its own](https://talgatiko.github.io/ru/blog/lt-lm-home-speed/#experiment-18) | 5 |
| 19 | [Whether a solution method can be transferred to another network](https://talgatiko.github.io/ru/blog/lt-lm-knowledge-banks/#experiment-19) | 9 |
| 20 | [Whether the network can reduce its own workload](https://talgatiko.github.io/ru/blog/lt-lm-training/#experiment-20) | 6 |
| 21 | [How core size depends on the form of knowledge representation](#experiment-21) | Appendix |

<a id="experiment-21"></a>

## Experiment 21. How Core Size Depends on the Form of Knowledge Representation

In one series of experiments, I would vary the size of the computational component; in another, the form in which the same information is made available to it. At the intersection of these two series, we can look for the smallest configuration that still gives the correct answer within the allotted time.

### What to Give the Network

Let us construct a history of several fictional cities. Over the years, they annexed settlements, changed their boundaries, and sometimes transferred parts of their territory to their neighbors. We will record the population of each area. Then, for any pair of dates, we will be able to verify the answer independently and determine where the network went wrong.

Let us prepare five representations of the same material.

| Representation | What the network receives |
|---|---|
| Original texts | Censuses and decisions on boundary changes |
| Linked facts | Dates, territories, population figures, and links between entries |
| Trainable vectors | Tables prepared from the same documents |
| Transformation bank | Data and learned operations for matching territories and recalculating figures |
| Program bank | Data, operations, and methods for selecting the next action |

We will use the same facts in every configuration. We will train solution methods on other cities. We will select the test combinations of dates and territories after preparing the banks. If the bank's creator has already calculated the answer for a particular pair, we will exclude it from the test. We will record the preparation time for each representation separately.

### How to Reduce the Computational Component

| Configuration | What exactly we count |
|---|---|
| 35 billion parameters | The baseline model for comparison. For MoE, we will report active parameters per token separately |
| 3 billion | A dense student with a reading module |
| 1 billion | A multipass LT-LM network |
| 100 million | An intermediate compact network |
| About 30 million outside the bank | Micro with vocabulary and projections, including 11.6 million recurrent weights |
| About 3 million in the recurrent block | The reduced configuration from experiment 6. With the same 18.87 million other weights outside the bank, about 21.8 million will remain |
| Zero trained weights of its own | The executor also loads control programs and input and output transformations from the bank |

For Micro, the figures of 30.5 and 11.6 million describe a single design. To compare it with the others, we will record separately for each version all parameters outside the bank, the recurrent component, the bank's parameters, and the volume of weights permanently resident on the chip. A program that the processor loads and never unloads will also count toward occupied local memory.

### How to Select the Result

Before running the experiments, we will define the question classes and the acceptable loss of quality relative to the large model. We will divide the tasks into looking up a single fact, comparing several entries, and choosing a calculation method. We will separately test questions for which the available information is insufficient. We will give every configuration the same task on identical hardware.

We will start timing when the question is received. We will include search, entry transfer, reading the input text, and generating the answer. For each task, we will save the answer, the verification result, total time, number of passes, number of distinct selected parameters, amount of computation, and volume of data transferred. We will retain errors and deadline overruns in the sample. We will repeat the runs with cold and warm caches.

For each representation and task class, we will find the smallest of the tested cores that stays within the quality tolerance and answers faster than the large model. If no such core exists, we will note that separately. We will supplement the averages with a list of tasks where at least one condition was not met.

We will then increase the number of cities tenfold while keeping the complexity of each question unchanged. Will we need a larger core, or will expanding the bank be enough? This would let us test the main hypothesis that the size of the computational component is independent of the amount of accumulated knowledge.

[Back to the table of contents](https://talgatiko.github.io/ru/blog/lt-lm-series/)
