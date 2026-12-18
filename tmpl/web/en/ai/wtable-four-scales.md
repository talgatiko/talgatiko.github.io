---
description: "Four scales of external memory: a 4-billion-parameter network,
  banks from 145 GB to 13 TB, construction costs, and a comparison with training
  large models."
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/wtable-four-scales.md
author: Талгат Зайниев
date: 2026-12-08
title: "From 145 GB to 13 TB: How Much Does a Language Model's Memory Cost in Tables?"
source_sha256: 42abca4770dd0513a4dd5b5ca28434f8e176ef4ad66cfba4da2db8fa60beca0c
approval_sha256: 42abca4770dd0513a4dd5b5ca28434f8e176ef4ad66cfba4da2db8fa60beca0c
translation_source_sha256: 42abca4770dd0513a4dd5b5ca28434f8e176ef4ad66cfba4da2db8fa60beca0c
translation_input_sha256: cd490d706e7100b63c018c370d336220abf17d15076c8f3dfa39d02c421b8b38
translation_engine: Codex
translation_model: gpt-6-astra
---
# From 145 GB to 13 TB: How Much Does a Language Model's Memory Cost in Tables?

In his work on **wtable-lm**, Youngseong Kim assembled a language model from two parts. First, a program counted patterns in 31.8 billion tokens and recorded them in tables. The author then trained a neural network with 103 million parameters to use this bank. In his experiment, the network with tables predicted text more accurately and performed slightly better on benchmarks on average than the same network without them. [Youngseong Kim's paper](https://www.preprints.org/manuscript/202611.3172), [project repository](https://github.com/Kim-Ai-gpu/wtable-lm).

The tables store possible text continuations and scores for each option. Some entries account for neighboring tokens, others for words at a distance from one another, and still others for relationships between groups of words with similar meanings. For example, after the Russian phrase “вступил в” (“entered into”), the bank might suggest “силу” (“force”) or “должность” (“office”). The neural network takes the rest of the context into account and decides how useful each suggestion is. The tables themselves remain unchanged during network training. [Description of the approach on the author's website](https://weights-as-code.pages.dev/).

I am interested in how far this design can be developed. If a substantial share of the patterns in text is stored in a bank accessible to the model, how small can the network itself remain? I propose taking a network with **4 billion parameters** and progressively increasing its external memory: from a bank on a home storage drive to a multi-terabyte array whose source data is comparable in scale to the data used to train the largest models.

My hypothesis is that this separation will make it possible to build systems with the capabilities of much larger neural networks, while building and updating their banks will cost orders of magnitude less than full training. To test this hypothesis, we need to find the right balance between the sizes of the network and the tables. Below is a cost calculation for several scales of such an experiment.

I believe that **the same base model with 4 billion parameters** will most likely work with banks of different sizes. The logical work—understanding the query, reasoning, and constructing the response—remains in the neural network, while it obtains factual information from the tables through the patterns and possible text continuations stored there. Expanding or updating the bank would then change the information available to the system while retaining the base model. I propose testing this division of roles in an experiment with one trained network and several interchangeable banks.

## How to Choose the Bank Size

Let us take **20 training tokens per parameter** as our starting ratio. This order of magnitude corresponds to the Chinchilla guideline for compute-optimal training. For a dense network with 27 billion parameters, that gives 540 billion tokens. For a hypothetical scale of 35 billion, it gives 700 billion; for 2.4 trillion, 48 trillion. These volumes define our scenarios; they do not describe Qwen's actual corpora or establish an optimal ratio for sparse models. For DeepSeek-V3, we use the published figure of **14.8 trillion tokens**. [Chinchilla](https://arxiv.org/abs/2203.15556), [DeepSeek-V3 technical report](https://arxiv.org/abs/2412.19437).

In the original wtable-lm work, a bank built from 31.8 billion tokens occupies 7.96 GiB. Linear extrapolation of this ratio gives sizes from **145 GB to 12.9 TB** for the selected scenarios. The actual growth of the bank and the effect of removing rare combinations have yet to be measured at larger scales.

At the same time, I expect **the final banks to be considerably smaller than these linear estimates**. As the corpus expands, many combinations will recur: for an existing entry, it is enough to increment its counter. Selecting which combinations are worth retaining will reduce the size further. Larger runs will show how strong this effect is; in the table below, I retain the linear calculation without factoring in the expected reduction.

In all four variants, we keep our network the same: **4 billion parameters and 80 billion training tokens**. The tables, however, are built from the entire corpus at the corresponding scale. Thus, the amount of available statistics increases, while the cost of training the compact network remains unchanged in the calculation.

## How Much It Costs to Build the System

To estimate construction time, I wrote a converter in Go and processed **1 GB of text**. The run took about **39 minutes**, with peak memory consumption of **13.7 GB**. Measured CPU time, including local sorting, was **8.82 µs per input token**. After processing, the counters can be sorted and merged in batches while reading of the corpus continues. There is no need to store the entire intermediate stream at once.

For large banks, let us assume an Amazon EC2 server with **96 physical cores**, an average load of 48 cores, and an assumed rate of **$18.12 per hour**. We also account for the global merge: 0.60 server-hours per terabyte of intermediate records, with half of its time overlapping local processing. This is a scenario estimate for the global stage, not the result of measuring it in full. Details of the method and the cost estimate for open corpora are provided in a [separate article](https://talgatiko.github.io/ru/blog/wtable-open-corpora/).

We estimate the main training computations using the formula \(C\approx6N_{\text{активных}}D\). In a dense model, all parameters are used for each token: 27 billion in the comparison network and 4 billion in ours. In an MoE model, all experts are trained, but each token is routed to only a selected subset. Thus, for Qwen 35B-A3B, the formula uses 3 billion active parameters, and for the model with 2.4 trillion parameters, 71 billion. The total number of weights also affects memory requirements and cluster organization. [Method for estimating MoE FLOPs](https://openreview.net/pdf?id=l9FVZ7NXmm).

We retain an effective H100 throughput of 750 trillion FLOP/s and a common assumed rate of **$6.88 per GPU-hour**. For our network, this amounts to about **711 H100-hours and $4 892**. For DeepSeek, we use the published 2.664 million H800-hours of pretraining and apply the same monetary rate. H800 and H100 are different accelerators, so this row compares monetary scenarios. The FLOPs calculation estimates the main computations at the assumed throughput; actual MoE cluster rental costs also depend on accommodating all weights, data exchange, and accelerator utilization.

| Metric | Dense model with 27 billion parameters | Qwen 35B-A3B analogue | DeepSeek-V3 | Qwen4-Max analogue |
|---|---:|---:|---:|---:|
| Total parameters of the comparison model | 27 billion | 35 billion | 671 billion | 2.4 trillion |
| Active parameters | 27 billion | 3 billion | 37 billion | 71 billion |
| Corpus for comparison and bank construction | 540 billion tokens | 700 billion tokens | 14.8 trillion tokens | 48 trillion tokens |
| **Completed bank size** | **145 GB** | **188 GB** | **3.98 TB** | **12.9 TB** |
| Bank construction, server-hours | 33.5 | 43.4 | 917 | 2 976 |
| Construction time | 33.5 h, 1 server | 43.4 h, 1 server | 4.8 days, 8 servers | 15.5 days, 8 servers |
| **Bank construction cost** | **$607** | **$786** | **$16 625** | **$53 918** |
| Training the comparison model, GPU-hours | 32 400 | 4 667 | 2 664 000, H800 | 7 573 333 |
| **Cost of training the comparison model** | **$222 912** | **$32 107** | **$18.33 million** | **$52.10 million** |
| Training our network with 4 billion parameters | $4 892 | $4 892 | $4 892 | $4 892 |
| **Our network + bank construction** | **$5 499** | **$5 679** | **$21 517** | **$58 810** |
| **Cost ratio: comparison model pretraining / our network with its bank** | **40.5 times** | **5.7 times** | **852 times** | **886 times** |

The last row is the cost of pretraining the comparison model divided by the sum of training our network and building its bank. For example, at the Qwen 35B-A3B scale, this is $32 107 / ($4 892 + $786) ≈ 5.7. For DeepSeek, it is $18.33 million / $21 517 ≈ 852. The differences between the ratios arise from the number of active parameters and the training volume of the comparison models. In every case, our network is trained on 80 billion tokens; the entire larger corpus passes through the table builder. It is this division of work that creates the hypothesized savings.

All amounts refer to the chosen cost model and are not Qwen's published budgets. They exclude research runs, additional repeated passes through layers, storage, and paid data transfer. Equal quality between the systems is the goal of the proposed experiment; the cost ratios shown describe the cost of preparing its variants.

**The scale of a dense model with 27 billion parameters.** A 145 GB bank fits on an ordinary home NVMe drive. Its construction is estimated to take about a day and a half on one server and cost $607; including network training, the total is $5.5 thousand, versus $223 thousand for the dense model. This is a convenient starting scale for testing: the contribution of the tables can be investigated without building multi-terabyte infrastructure.

**The Qwen 35B-A3B scale.** A hypothetical corpus of 700 billion tokens gives a bank of about 188 GB and a total preparation cost of $5.7 thousand. Estimating the main training computations for the comparison MoE network using 3 billion active parameters gives $32.1 thousand—5.7 times as much. This ratio is lower than for the dense network with 27 billion parameters: a sparse model uses substantially fewer weights per token. Here, 35 billion is the nominal size of the core MoE network, excluding its separate n-gram representations and auxiliary modules. [Description of Qwen 35B-A3B](https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b).

**The DeepSeek-V3 scale.** Processing the same 14.8 trillion tokens gives, by linear estimation, a bank of approximately 4 TB. Eight servers can build it in about 4.8 days for $16.6 thousand. Including training of the compact network, the total is $21.5 thousand, versus $18.33 million when DeepSeek's published GPU-hours are recalculated at the common rate. Such an experiment would test whether a small network can use statistics from a flagship-scale corpus while retaining the option of hosting the bank locally on a fast drive.

**The scale of a model with 2.4 trillion parameters.** For the scenario with 48 trillion tokens, the bank grows to approximately 12.9 TB. Construction is estimated at 15.5 days on eight servers and $53.9 thousand; the entire system at $58.8 thousand. For the comparison MoE model, we take 71 billion active parameters, as in Qwen4-Max: its hypothetical training on such a corpus comes to $52.1 million. This is where the difference between accumulating statistics in a bank and repeatedly updating the weights of a large network becomes especially pronounced. [Qwen4-Max parameters in Alibaba's announcement](https://data.alibabagroup.com/ecms-files/1532295521/cecc5998-4c9c-4267-9e18-dafbfe2aa10f/%5BPress%20Release%5D%20Alibaba%20Unveils%20Qwen4-Max.pdf).

## How the System Will Work for the User

In a fully local configuration, the neural network runs on the graphics card, the bank is stored on NVMe, and the most frequently used entries are held in RAM. For a 145–188 GB bank, this is an ordinary home computer configuration. A 4 TB bank can also be hosted locally; a 13 TB array will require greater drive capacity.

With remote hosting, the user retains the network, a local portion of the tables, and a cache. The client requests missing entries in a single batch over a persistent gRPC connection and caches the responses. This arrangement allows a small computer to access a large shared bank. Its speed depends on how often all the information for the next token is already available locally.

As a reference point, we retain **one RTX 5090 and 4 ms per token** for the network without waiting for the tables—250 tokens/s. A scenario with 12 lookups per token, an NVMe read time of 0.1 ms, and a remote request latency of 20 ms gives the following estimates:

| Cache hit rate | Fully local bank | Missing entries on a server |
|---:|---:|---:|
| 90% | 243 tokens/s | 55 tokens/s |
| 99% | 249 tokens/s | 159 tokens/s |

This is a latency model with independent cache hits, not a measurement of a completed system. Bank size alone does not determine speed: the distribution of requests, the volume of reads, and cache efficiency need to be measured, for example with 50 GB of RAM.

A small network can also make repeated passes through some layers with shared weights, spending more computation on a difficult answer. This mode allows memory capacity and processing depth to be investigated separately. Its additional costs need to be measured during training and generation; they are not included in the estimate above. [Universal Transformers](https://arxiv.org/abs/1807.03819).

## The Experiment I Propose

We can start with a 145–188 GB bank and a network with 4 billion parameters. Compare several bank sizes for one network, and several network sizes for one bank. A control run without tables will reveal their contribution. Quality should be evaluated on common tasks while also measuring generation speed and preparation costs.

If increasing the bank size continues to bring benefits, the next step is several terabytes. This sequence will establish where external memory provides a greater gain than enlarging the network itself, and how much computation is needed to use it. The calculation points to an affordable path for this test: from an experiment costing a few thousand dollars to a bank built from tens of trillions of tokens for tens of thousands. I invite laboratories and companies to test how much of a large language model's capabilities can be obtained this way.
