---
title: "Loop-and-Table LM: a small neural network with a large table memory"
source: Авторская статья
description: A language model architecture with repeated passes and trainable table memory.
author: Талгат Зайниев
date: 2026-12-11
source_sha256: 7527b96bd530f418bc909e71ec058e794736add5b32150827a546d43e2894486
approval_sha256: 7527b96bd530f418bc909e71ec058e794736add5b32150827a546d43e2894486
translation_source_sha256: 7527b96bd530f418bc909e71ec058e794736add5b32150827a546d43e2894486
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Loop-and-Table LM: a small neural network with a large table memory

I propose investigating Loop-and-Table LM, an architecture in which a small dense network reasons while a substantial share of the learned patterns is stored in a large trainable table. Within each pass, the network requests rows from the bank, combines them with its current state, and processes the result through a shared block of layers.

My hypothesis is that the amount of knowledge available to the model can be substantially increased while keeping the computing network small. If this succeeds, new knowledge could be added by training a replaceable bank. How close such a system could come to the quality of a large model, and how much updating it would cost, are questions for an experiment.

## Starting assumptions

For the initial calculation, I use a network with **1 billion parameters**, **two passes**, and a **1 TB** bank. At one byte per parameter, the network weights occupy about 1 GB. For comparison with models of other sizes, I assume that table memory stores knowledge less densely and requires three times as much space as the main weights of the model being compared. A smaller bank may prove sufficient in practice.

Each client is allocated **1 GB of cache per million context tokens**. Over two passes, the network selectively reads **1 MB of cache per position**. Each pass performs one batch of 48 bank row requests, for a total of 96 logical reads per position.

For both the server and the home computer, I assume a **twofold overall speedup from MTP**, accounting for the cost of preparing and verifying the draft.

## The compute barrier

Training frontier language models requires ever greater computing resources. According to the [Stanford AI Index 2026](https://hai.stanford.edu/assets/files/ai_index_report_2026.pdf), industry produced more than 90% of notable models in 2025, while the compute available for training continued to grow. The [OECD](https://www.oecd.org/en/publications/artificial-intelligence-and-competitive-dynamics-in-downstream-markets_ccf0624a-en/full-report/component-5.html) notes that computing infrastructure and related resources are concentrated among a limited number of large companies, which may make it harder for new competitors to emerge.

If training and updating the bank can preserve quality at substantially lower cost, strong language systems could also be built by those who currently struggle to overcome the compute barrier: universities, small companies, and independent researchers.

## The foundation of the architecture: a table and a small network

In the longer term, I envision a system with interchangeable networks and banks. The base network determines the model's behavior and learns to extract meaning from the table vectors. Banks are trained separately and can differ in size and specialization. For example, different compatible networks could then read the same medical bank, while one network could work with both a medical bank and a general-purpose bank. This requires networks and banks to share a way of addressing rows and interpreting their vectors.

**Diagram 1. One base network with a replaceable knowledge bank.**

```mermaid
flowchart TD
    context["Контекст клиента"] --> query["Сформировать запрос текущего прохода"]
    query --> bank
    bank[("Подключённый банк<br/>общий или специализированный")] -->|"Векторы выбранных строк"| model
    model["Плотная сеть · 1 млрд параметров<br/>В первом эксперименте веса фиксированы"]
    model -->|"Обновлённое состояние для следующего запроса"| query
    model -->|"После последнего прохода"| answer["Продолжение ответа"]
    classDef memory fill:#e5f3eb,stroke:#277350,color:#13291e,stroke-width:2px
    classDef network fill:#e6effc,stroke:#345f96,color:#142c48,stroke-width:2px
    class bank memory
    class model network
```

DeepSeek-V4.1-Flash is a model with 40 layers and an MoE architecture: its main network contains 552 billion parameters, of which about 16 billion are activated during generation. In addition to the network, it uses Engram trainable table memory with 196 billion parameters, a compressed context cache, and the DSpark speculative generation mechanism. Details are provided in the [DeepSeek technical report](https://arxiv.org/html/2609.19969).

For Loop-and-Table LM, DeepSeek's techniques for handling long context are of interest. In the proposed architecture, the bank is substantially larger, the computing network is dense, with no experts, and repeated passes compensate for the small number of layers.

## Tables as part of a language model

In [Youngseong Kim's wtable-lm](https://www.preprints.org/manuscript/202611.3172), a program counts textual patterns and stores continuation candidates with scores. A small neural network learns to use these hints. In [DeepSeek's Engram](https://arxiv.org/abs/2601.07372) and Qwen's n-gram embeddings, the tables contain trainable numerical vectors. Based on a combination of tokens, the model selects several rows and incorporates them into its computations.

In [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), the n-gram embedding contains about **51 billion parameters** in addition to the 125 billion parameter main network; addresses are selected from combinations of two and three tokens, and the data is introduced at the second layer. In [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B), n-gram embeddings account for about **20 billion parameters** in addition to the 35 billion parameter main network. Qwen4's design is described in more detail in the [Hugging Face analysis](https://github.com/huggingface/blog/blob/main/qwen4.md).

The main version of Loop-and-Table LM uses a **trainable n-gram table** that returns vectors for the network's internal states. The calculations below refer to this bank. A **statistical bank inspired by wtable-lm** is an additional avenue: in later experiments, it could be connected to the model as a source of information from new materials. These memory formats differ and require corresponding ways of interacting with the network.

### How the trainable table could be updated

During training, the bank receives gradients through the base network. For each text segment, the network selects rows on each pass, uses the retrieved vectors to predict the continuation, and the prediction error allows the selected rows to be adjusted. In the first experiment, only the bank vectors change. This makes it possible to test exactly what the system has learned from the new materials and whether knowledge previously stored in the bank has been retained.

The main economic question for future experiments is **how much compute, time, and money the initial training and subsequent updates of such a table will require** with a fixed base network. The generation cost estimates below do not answer this question.

Increasing the size of the overall table does not necessarily increase the number of rows read per token. Bank capacity, the number of accesses, and the size of the computing network can therefore be varied separately.

## Loops: more computation with the same weights

The first query is determined by the n-grams of the current context. For the calculation, consider a version in which the result of the first pass refines the second query. For example, an n-gram specifies a group of rows, while the network state selects which part of the group to access. The network receives new vectors, combines them with its already updated state, and executes the same block again. This may allow it to refine the answer before outputting the next token.

The number of passes can be chosen according to the difficulty of the task. This can be tested by comparing one, two, and four passes on identical prompts.

## Multiple tokens per step and advance lookup

The MTP (*multi-token prediction*) block proposes several next tokens based on the context already processed. The main network verifies the draft positions in one batch. Causal attention gives each position access only to preceding tokens. Processing them together allows the same weights read from memory to be used for multiple positions. [Paper on speculative decoding](https://arxiv.org/abs/2302.01318).

**Diagram 2. One generation step with MTP.** The main flow runs from top to bottom in the center. The MTP draft, shared bank, and client cache are shown at the sides. The two passes use the same block of weights but make separate queries to the bank.

```mermaid
flowchart TD
    ctx["Подтверждённый контекст клиента"] --> batch["Позиции для проверки"]
    batch --> enc["Начальные слои · подготовка состояний позиций"]
    enc --> pass1["ПЕРВЫЙ ПРОХОД<br/>Запрос 1 по n-граммам → добавить векторы → выполнить общий блок"]
    pass1 -->|"Обновлённое состояние позиции"| pass2["ВТОРОЙ ПРОХОД<br/>Запрос 2 по обновлённому состоянию → добавить векторы → выполнить тот же блок"]
    pass2 --> head["Выходная голова · оценка продолжения"]
    head --> verify["Проверка черновика слева направо"]
    verify --> out["Выдать принятый префикс и следующий токен"]

    ctx -.-> mtp["MTP · черновая цепочка"]
    mtp -.-> batch
    bank[("Общий банк · кеш GPU → RAM → NVMe")]
    bank -.->|"Векторы запроса 1"| pass1
    bank -.->|"Векторы запроса 2"| pass2
    kv[("KV-кеш клиента")] -.-> pass1
    kv -.-> pass2
    out -.->|"Сохранить состояния принятых позиций"| kv

    classDef memory fill:#e5f3eb,stroke:#277350,color:#13291e,stroke-width:2px
    classDef network fill:#e6effc,stroke:#345f96,color:#142c48,stroke-width:2px
    class bank,kv memory
    class enc,pass1,pass2 network
```

1. **Prepare the draft.** Suppose MTP proposes the sequence `A B C D`. The tokens immediately determine the addresses for the first query at each position. These rows are read in parallel with computation in the initial layers. A row predictor for the second query could also be tested.
2. **Verify the positions in a batch.** For each position, the network executes the shared block twice. The second query is refined using the state after the first pass, so the exact addresses for the second batch become known only after that pass. At 48 rows per pass, this gives 96 logical reads per position being verified.
3. **Output the accepted prefix.** In greedy generation, if the main network agrees with `A B` but chooses `X` instead of `C`, the result of the step is `A B X`. The states of rejected positions are discarded. The main network will compute the state of `X` at the next step. In generation with sampling, acceptance is determined by the speculative decoding algorithm.

The speedup depends on the number of tokens output and the time taken to verify the batch. If an MTP cycle outputs an average of three tokens and takes 1.5 times as long as a normal single-token step, the speedup is ×2. The cycle time includes MTP, both passes, and bank reads for all verified positions, including rejected ones.

## How large the table could be

As a common reference, assume **one byte per parameter of the original main network**, including all MoE experts, and a table three times that size. The table may use a different representation, and the stated precision does not indicate the size of the original model files. Additional n-gram tables and MTP blocks in the original models are excluded from the calculation base; they are listed separately. 1 TB = 1000 GB.

| Original open model | Main network: total / active | Nominal weight size at 1 byte | Loop-and-Table LM: network and table |
|---|---:|---:|---|
| [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | 27 / 27 billion | 27 GB | 1 billion parameter network + **81 GB** table |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | 35 / about 3 billion | 35 GB | 1 billion parameter network + **105 GB** table |
| [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) | 125 / 6 billion | 125 GB | 1 billion parameter network + **375 GB** table |
| [DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) | 552 / 16 billion during generation | 552 GB | 1 billion parameter network + **1 656 GB** table, or **1.656 TB** |
| [Qwen3.8-2.4T-A95B](https://developer.nvidia.com/blog/serve-qwen3-8-2-4t-a95b-a-2-4t-parameter-model-with-configurable-reasoning-on-nvidia-gb300-nvl72/) | 2 400 / 95 billion | 2 400 GB | 1 billion parameter network + **7 200 GB** table, or **7.2 TB** |

The nominal main-network size excludes the original models' MTP blocks and table memory. For Loop-and-Table LM, each bank size in the table is listed separately from the 1 GB of base-network weights, MTP, and client caches.

Thus, the **1 TB** table in the example below falls between the nominal scales of Flash-Next and DeepSeek-V4.1-Flash.

## A million tokens of context

Each client needs its own working context memory. The goal is to keep it at roughly **1 GB per million tokens**, including the state of repeated passes. The knowledge table is not included in this gigabyte: it is shared across clients.

A starting point already exists. DeepSeek-V4.1-Flash reports **890 bytes of global KV cache per token**, about 890 MB per million tokens. To achieve this, the model combines compressed sparse attention, reuse of the global cache across multiple layers, and an FP4 representation. Local windows and working buffers are accounted for separately. [DeepSeek technical report](https://arxiv.org/abs/2609.19969).

In our budget, 1 MB per position is the total amount of history read over two passes. When testing the implementation, reads by the indexer and the local window need to be measured separately, and it must also be established whether repeated passes can use a single compressed state.

## One bank for many clients

Suppose the server handles many requests simultaneously. A copy of the network on the GPU, shared across clients, and each client's individual cache reside in GPU memory, while the **1 TB bank resides in server RAM and is shared by all clients**. Each GPU stores a local portion of the table for its copy of the model. These local portions may be fully duplicated.

A GPU can directly access mapped pinned host memory without separate CPU-core work for each read. The addresses for the first pass are known in advance from the tokens, so lookup can begin in parallel with the start of model computation. [NVIDIA CUDA guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html).

In the calculation below, we assume only a **5% hit rate in local GPU memory**; the remaining 95% of rows are read from RAM. As the number of clients increases, less space remains for the local table because their caches grow in total size.

## Comparison on a server with 4 B200 GPUs

The server used for the calculation has four NVIDIA B200 GPUs with 180 GB of HBM each, 2 TB of RAM, and a fast storage drive. [B200 specifications](https://docs.nvidia.com/reference-architectures/hgx-ai-factory-h100-h200-b200/components).

For our system, we place one copy of the model on each GPU. With 256 clients, each card serves 64 clients: nominally 8-bit weights occupy about 1 GB, client caches occupy 64 GB, a working reserve including MTP and its buffers occupies 16 GB, and the remaining **99 GB** is used for a local duplicated portion of the table. The size of MTP and its buffers is not specified separately; if they require more reserve, the available table cache will shrink.

When changing banks, the number of accesses per token can stay the same. What changes is the proportion of rows that fit in fast memory. For example, on the server with 256 clients, an 81 GB bank would fit entirely in the remaining 99 GB of each B200, whereas a 7.2 TB bank exceeds the capacity of all the server's RAM. Speed for such configurations must be calculated according to their memory placement.

**DeepSeek measurement conditions.** Lambda ran DeepSeek-V4.1-Flash on four B200 GPUs in vLLM with tensor parallelism and DSpark enabled. At each load level, the server processed 512 requests with approximately 8 192 input tokens and 1 024 output tokens each. The table shows output tokens per second over the entire run. For Loop-and-Table LM, the calculated speed is for continuous generation after processing the input. [Lambda measurement and methodology](https://lambda.com/inference-models/deepseek-ai/deepseek-v4.1-flash).

| Concurrent clients | Loop-and-Table LM with MTP, calculated continuous generation, output tokens/s | DeepSeek with DSpark, Lambda measurement over the full run, output tokens/s |
|---:|---:|---:|
| 1 | **≈1 942** | 375 |
| 16 | **≈30 180** | 2 315 |
| 64 | **≈108 368** | 3 714 |
| 256 | **≈307 571** | 4 859 |

With 256 clients, the main monetary estimate for Loop-and-Table LM is **$0.0281 per million output tokens during continuous generation**. At an aggregate speed of 307.6 thousand tokens/s, a million tokens takes about 3.25 s of operation by the entire server. The conversion uses a rate of $31.16/h for four B200 GPUs. Any surcharge for a configuration with 2 TB of RAM is excluded. [Reference rate](https://gpuledger.dev/gpus/b200/4x/).

## What the speed calculation is based on

Each pass reads 48 rows of 256 bytes each. With a 5% GPU cache hit rate, the two passes together read an average of **23.35 kB per position** from RAM. Within one pass, the addresses can be sent as a batch. With 64 clients per GPU and 25 GB/s of effective bandwidth, each batch takes 10 μs of fixed latency and about 30 μs of transfer time. Two sequential queries take about **80 μs**. The calculation assumes that all four cards receive this bandwidth simultaneously and that the hit rate is the same in both passes.

For a batched step on one GPU, we budget an upper estimate of 2 GB of weight reads. The initial layers execute once and the shared block twice. The step budget includes **0.5 ms** to read these 2 GB from HBM at 4 TB/s, **0.5 ms** for overhead operations, approximately **4 billion FLOP per client** at an effective rate of 0.45 petaFLOPS, and selective reading of **1 MB of client cache over two passes** at 4 TB/s. The FLOP count covers two passes through the main weights; forming both queries, table projections, the indexer, and additional attention operations are included in the overall overhead budget. These quantities are added together without any additional benefit from overlap.

With 64 clients on one GPU, a step takes about **1.665 ms**. In that time, the four cards output 256 tokens, or about **153.8 thousand tokens/s without MTP**. The same formula is used for the other rows, with clients distributed evenly across the cards. For a single client, generation runs on one card.

## A home computer

For the home scenario, we use an RTX 5060 Ti with 16 GB of GPU memory and a 1 TB bank. Frequently used rows are cached in memory, while the entire bank resides on NVMe storage. [Graphics card specifications](https://www.nvidia.com/en-in/geforce/graphics-cards/50-series/rtx-5060-family/).

After placing the network, MTP, the client cache, and working buffers, the remaining GPU memory holds hot rows from the bank. With a 5% hit rate in GPU memory, the load on NVMe depends on what proportion of the remaining accesses hit RAM.

| RAM hit rate after checking GPU memory | Nominal NVMe reads per token | Speed without MTP |
|---:|---:|---:|
| 0% | 91.2 | ≈77.2 tokens/s |
| 90% | 9.1 | ≈112.9 tokens/s |
| Almost 100% | Almost 0 | ≈119.0 tokens/s |

The calculation assumes 2 GB of weight reads per token over two passes at an effective GPU memory bandwidth of **300 GB/s**, another 1.5 ms of overhead, about 4 billion FLOP at 30 trillion FLOP/s, 1 MB of client-cache reads, and two batches of memory row accesses taking 0.05 ms each. Reading 1 MB at the same bandwidth takes about 0.003 ms and is included in the rounded overhead. For NVMe, a nominal serial calculation of **20 000 reads/s** is used; as a reference, the [Samsung 990 Pro](https://www.samsung.com/uk/memory-storage/nvme-ssd/990-pro-4tb-nvme-pcie-gen-4-mz-v9p4t0bw/) specifies up to 22 000 random 4 KB reads/s at a queue depth of 1. A physical read may differ from a logical row request, while a parallel queue and overlapping operations change the latency.

With an almost complete cache hit rate, the home system produces about 119 tokens/s without MTP. With the assumed twofold speedup, the target for one RTX 5060 Ti is **238 tokens/s**. With frequent NVMe accesses, the result will also depend on whether prefetching can retrieve rows by the start of verification.

## A question worth testing

For the first experiment, I propose taking one prepared base network, fixing its weights, and separately training two replaceable banks of the same size on materials from different domains. Then give the network the same questions with each bank and with the table disabled. The questions should test information from the materials but differ in wording from the training examples. If the answers change with the connected bank while retaining quality on general tasks, the next step would be to test banks of different sizes and their transfer between base networks.

After that, one condition can be varied at a time: bank size, network size, and number of passes. Comparing answer quality after each change will show where the next gigabyte is better placed: in the weights or in the table. The economic rationale for the architecture depends on this and on the cost of training the bank.
