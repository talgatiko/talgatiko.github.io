---
title: How Much of a Large Language Model’s Work Can Be Moved into Tables?
description: A 4-billion-parameter network, statistical tables, and an
  experiment to find out whether they can approach the quality of DeepSeek-V3.
date: 2026-12-04
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/deepseek-wtable.md
source_sha256: cad2dc0e25c635ed124e3e84aee92b922351867563813dbbe823b4a866f279ec
approval_sha256: cad2dc0e25c635ed124e3e84aee92b922351867563813dbbe823b4a866f279ec
translation_source_sha256: cad2dc0e25c635ed124e3e84aee92b922351867563813dbbe823b4a866f279ec
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# How Much of a Large Language Model’s Work Can Be Moved into Tables?

In his work on **wtable-lm**, Youngseong Kim built a language model from two parts. First, a program counted patterns in 31.8 billion tokens and recorded them in tables. The author then trained a 103-million-parameter neural network to use these tables. In his experiment, the network with tables predicted text more accurately and performed slightly better on average on benchmarks than the same network without them. [Youngseong Kim’s preprint](https://www.preprints.org/manuscript/202611.3172).

The tables store possible text continuations and scores for each option. Some entries account for neighboring tokens, others for words that occur at a distance from one another, and still others for relationships between groups of words with similar meanings. For example, after “took,” a table might suggest “effect” and “office.” The neural network considers the rest of the context and decides how useful each suggestion is. The tables themselves remain unchanged during network training. [Description of the tables on the author’s website](https://weights-as-code.pages.dev/).

## What This Approach Could Offer at the Scale of DeepSeek-V3

I am interested in how many parameters a neural network needs if it can obtain some text patterns from tables. If **4 billion parameters and about 4 TB of tables** make it possible to approach the quality of DeepSeek-V3, such a system could run on a relatively inexpensive computer. Training and retraining the network could then cost hundreds of times less.

The savings depend on how much the network can be reduced. If comparable quality requires roughly half as many parameters as DeepSeek-V3, and the multiterabyte bank noticeably slows generation, the gains will be more modest. To find this boundary, I propose varying the sizes of the network and the tables independently and comparing the results on the same tasks.

A compact network can also run some of its layers several times using the same weights. This gives it more computation for processing context while keeping the parameter count unchanged. Repetitions increase computational costs at whichever stage uses them: training, generation, or both. [Universal Transformers](https://arxiv.org/abs/1807.03819).

## How Much It Costs to Build the System

DeepSeek-V3 has 671 billion parameters, of which about 37 billion are activated per token. According to its developers, pretraining on **14.8 trillion tokens** took **2.664 million H800-hours**. Let us use the same token volume for the tables. If the bank’s size grows in proportion to the input volume, the wtable-lm tables would grow from 7.96 GiB for 31.8 billion tokens to approximately **4 TB**. The actual size will depend on how many combinations remain after filtering. [DeepSeek-V3 technical report](https://arxiv.org/html/2412.19437v1), [wtable-lm preprint](https://www.preprints.org/manuscript/202611.3172).

To estimate the build speed, I processed **1 GB of text**. The run took about **39 minutes** and required a peak of **13.7 GB of memory**. Linear extrapolation gives about **36 thousand CPU-hours** for the full volume. This indicates the order of magnitude of the processing costs. Merging the results at full scale will require additional work.

For the 4-billion-parameter network, let us use **80 billion training tokens** as a reference point. At the assumed accelerator throughput, this comes to about **711 H100-hours** without additional layer repetitions. For comparison, we will apply a single hypothetical rate of **$6.88 per GPU-hour** to DeepSeek’s published H800 time and the compact network’s estimated H100 time. We will estimate table construction costs from the rental price of a CPU server with all its cores fully utilized. [Chinchilla reference for training volume](https://arxiv.org/abs/2203.15556), [P5 rate used in the calculation](https://www.cloudroutehq.com/aws/ec2-pricing), [C7i rate used in the calculation](https://instances.vantage.sh/aws/ec2/c7i.48xlarge), [C7i specifications](https://aws.amazon.com/blogs/aws/aws-weekly-roundup-c7i-instances-knowledge-base-for-amazon-bedrock-and-more-sept-18-2023/).

| One-time costs | DeepSeek-V3 | 4-billion-parameter network with tables |
|---|---:|---:|
| Network pretraining | $18.3 million | $4,892 |
| Table construction | — | $3,235 |
| **Total in the estimated scenario** | **$18.3 million** | **$8,127** |

The amounts in this scenario differ by a factor of approximately **2,250**. To find out the savings at comparable quality, we need to measure what network and table sizes deliver that quality and how much their complete construction and training will cost.

## How This Could Work for the User

In the **fully local version**, the network runs on the user’s computer, the entire bank is stored on a fast NVMe drive, and frequently needed entries are kept in RAM. In the **version with a remote bank**, the user keeps the network, a small table, and a cache locally. When the required entries are unavailable locally, the client requests them in a single batch over a persistent gRPC connection and saves the response for reuse.

As a reference point, let us assume **one RTX 5090 and 4 ms per token** for the network without waiting for tables. That is 250 tokens/s. With table accesses included, the scenario gives the following speeds:

| Share of accesses served from cache | Full bank stored locally | Full bank on a server |
|---:|---:|---:|
| 90% | 243 tokens/s | 55 tokens/s |
| 99% | 249 tokens/s | 159 tokens/s |

These estimates assume 12 accesses per token, a drive read time of 0.1 ms, and a server response wait of 20 ms, with independent cache hits. A single miss already means waiting for the server, so the share of **tokens that need no server request** is especially important for the remote version. This can be measured with a cache of, for example, 50 GB.

## How to Test the Idea

I propose starting with several small networks and tables. Compare several table sizes with the same network, then compare several network sizes with the same table. A control run with a network of the same size without tables will show their contribution. All variants and DeepSeek-V3 should be evaluated on the same benchmarks. For the table-based system, we should also measure the costs of building the bank and training, as well as generation speed with local and remote access.

Such an experiment will show where increasing the table size provides more benefit than increasing the network size, and whether it is worth scaling the system to 4 billion parameters and the full bank.

[Follow-up: how much it costs to build tables from open corpora](/en/blog/wtable-open-corpora/).
