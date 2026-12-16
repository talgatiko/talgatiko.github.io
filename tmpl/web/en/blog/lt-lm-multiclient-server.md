---
title: Terabytes of Knowledge and Hundreds of Users. An Artificial Intelligence Server
description: An LT-LM study of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-multiclient-server.md
source_sha256: 35d4d753ae322a71eac74fd0ad6b9e47083fe3bd7891c5e84348651b99913489
approval_sha256: 35d4d753ae322a71eac74fd0ad6b9e47083fe3bd7891c5e84348651b99913489
translation_source_sha256: 35d4d753ae322a71eac74fd0ad6b9e47083fe3bd7891c5e84348651b99913489
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Terabytes of Knowledge and Hundreds of Users. An Artificial Intelligence Server

*LT-LM. What the next generation of neural networks could become · Article 7*

Suppose 256 people are receiving answers at the same time. How many distinct model parameters must be read to produce one token for each person? And how much computation will each of those tokens require? In a multiuser system, the answers to these two questions can differ greatly.

As an example, I will take a server with eight graphics cards and a single shared memory. In the LT-LM Micro architecture, each card stores a small recurrent network and the histories of its assigned clients. A 500 GB or 2 TB bank of trained parameters resides in the server's RAM. On each pass, the network selects a 2 KiB row. As the number of clients increases, so does the number of these accesses.

Large mixture-of-experts (MoE) models have their own way of saving on reads. If several conversations need the same matrix at the same time, the graphics card can use it for all of them at once. I will start with what has already been measured.

## What Has Been Measured on Large MoE Models

In a [study presented at OSDI 2026](https://www.usenix.org/conference/osdi26/presentation/wang-wenxin), the authors used two AMD EPYC 9355 processors, 1.15 TB of RAM, and two RTX 5090 cards. During generation, the CPUs themselves performed expert computations with weights in RAM, while the graphics cards handled attention. This allows intermediate results to be transferred between the CPU and GPU while keeping the large expert matrices in RAM.

On short prompts in a single conversation, DeepSeek-R1 with 671 billion parameters produced 21.5 tokens/s, and Kimi-K2 with a trillion parameters produced 22.4. Both models ran in FP8. Let us look at how DeepSeek-R1's speed changed when generating several answers simultaneously.

| Concurrent conversations | Entire server, tokens/s | Average per conversation, tokens/s |
|---:|---:|---:|
| 1 | 21.5 | 21.5 |
| 2 | 33.6 | 16.8 |
| 4 | ≈34.0 | ≈8.5 |
| 6 | ≈34.6 | ≈5.8 |

The data comes from [section 4.3 of the study, figures 15 and 16](https://arxiv.org/html/2606.10493v1#S4.SS3). For four and six conversations, I calculated the speeds from the published factors of 1.58 and 1.61. On this server, the second conversation noticeably increased total output. The next four together added about one token per second.

In [another experiment on eight RTX 5090 cards](https://github.com/Unravl/deepseek-v4-flash-5090#readme), the developers placed a modified DeepSeek-V4-Flash-0731-REAP in GPU memory. It retained 160 of the 256 routed experts per layer. The authors measured generation without speculative decoding. Input processing time was excluded. For long conversations, each client's KV cache was prefilled with its own 50 thousand tokens of text.

| Conversations | History at the start of generation | Entire server, tokens/s | Median across conversations, tokens/s |
|---:|---|---:|---:|
| 40 | 50 thousand tokens | 1 606 | 36.8 |
| 50 | 50 thousand tokens | 1 578 | 29.4 |
| 50 | Empty cache | 1 718 | 33.3 |
| 56 | Empty cache | 1 971 | 33.8 |
| 64 | Empty cache | 2 058 | 31.4 |

Both experiments show why evaluating a server requires knowing where the weights are stored and where the computations run. In the first case, the researchers fitted a trillion-parameter model onto a node with 64 GB of GPU memory. In the second, they achieved high aggregate output with a model that fitted entirely in GPU memory. Along with the number of cards, the model, expert configuration, and engine also changed.

## How Sparsity Changes with Batch Size

In [DeepSeek-R1](https://huggingface.co/deepseek-ai/DeepSeek-R1/blob/main/config.json), each token at an expert layer is routed to eight of the 256 routed experts. If two tokens are sent to the same expert, its weights can be read once and applied to both. As the batch grows, both the number of distinct experts and the opportunity to reuse weights already read increase.

For illustration, suppose different tokens make independent choices and all experts are equally likely. The probability of skipping a particular expert for one token is 31/32. For a batch of B tokens, the expected fraction of experts used in a layer is **1 − (31/32)ᴮ**. Here, B is the number of tokens in one decoding step. The server may split clients into several batches.

| Tokens in batch | Average number of distinct experts | Fraction of the layer's experts |
|---:|---:|---:|
| 1 | 8 | 3.13% |
| 16 | 102 | 39.83% |
| 64 | 222.4 | 86.89% |
| 128 | 251.6 | 98.28% |
| 256 | 255.9 | 99.97% |

**The batch needs almost all experts, while each token still needs only eight.** In one step, we get 256 × 8 = 2 048 token-to-expert assignments. If every expert processed every token, there would be 65 536 such assignments. The 32-fold difference applies to the work of routed experts of equal size. Shared layers and attention are counted separately. The fraction of weights read does not determine the speed of the entire model.

In Micro, the unit of selection is much smaller. Take a 2 TB bank. It contains about 976.6 million rows of 2 048 bytes each. Producing one token for each of 256 clients at 64 passes per token requires **16 384 reads, or 32 MiB**. Even if no address is repeated, only **0.00168% of the bank** will be touched. For a 500 GB bank, the same reads will cover up to 0.00671%.

For MoE, we counted the coverage of experts in one layer; for Micro, the coverage of the entire bank across all passes. In both cases, this concerns selecting parameters from memory. Micro's computational core still performs all 64 passes for every token. The difference in these fractions shows how quickly clients bring the available memory into use. Translating it directly into a speedup factor would be a mistake.

## How to Assign Clients

```mermaid
flowchart TD
    B[("Общий банк в RAM · 500 ГБ или 2 ТБ")]
    B <--> G["Одна RTX 5090 из восьми"]
    B <--> O["Ещё семь карт с тем же устройством"]
    G <--> C["Кеш часто запрашиваемых строк"]
    G --> A["Первая копия ядра"]
    G --> D["Вторая копия ядра"]
    A <--> K["Отдельные истории клиентов 1–16"]
    D <--> L["Отдельные истории клиентов 17–32"]
```

The diagram shows the case of 256 concurrent conversations. Clients are distributed among the cards. If two people ask completely different questions, their answers can be prepared independently. They share the bank, while what one person writes remains in that person's history.

## A Micro Server with a 500 GB or 2 TB Bank

Take two [AMD EPYC 9655](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9655.html) processors with 96 cores each, 24 DDR5 modules of 128 GiB each, and eight [GeForce RTX 5090](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/) cards with 32 GB each. This gives us 3 TiB of RAM and 256 GB of GPU memory distributed among the cards. On a [dual-processor platform](https://www.amd.com/en/partner/articles/epyc-9005-series-processors.html), we will provide four PCIe 5.0 ×16 connections to each processor. The graphics cards alone account for up to 4.6 kW.

We are calculating continuous generation after the prompt has been processed. Each client has a separate conversation. Let us use a context of 8 192 tokens. Time to first token is not included in this estimate.

We store one bank in RAM for the entire server. On each RTX 5090, we will place two copies of the core, each with 84 computational blocks. With one CUDA block per SM, they will occupy 168 of the 170 SMs. This gives us 16 parallel workers. Each serves its clients in turn, switching between conversations after each token. The weights remain in registers, while the conversation state and its KV cache reside on its assigned card.

With 256 clients, each card handles 32 conversations. At 256 bytes of KV per position and a context of 8 192 tokens, that is 64 MiB of history per card. Even if all 32 conversations grow to a million tokens each, they will occupy 8.192 GB. Spare GPU memory can be used to cache popular rows.

For the first calculation, we will send all requests to RAM. A card can [read mapped host memory from a CUDA kernel](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#zero-copy). We will retain the [home system's budget](https://talgatiko.github.io/ru/blog/lt-lm-home-speed/) of 15 μs per pass, including reading a row from GPU memory. Suppose moving the bank to RAM adds 5 μs to each pass. This is additional latency that includes waiting for the last fragment of the row. At 64 passes, we get **40 + 64 × (15 + 5) = 1 320 μs per token**. One worker produces about 758 tokens/s, and all sixteen produce about 12 121 tokens/s.

## How Many Tokens Each Micro Client Will Receive

With up to 16 clients, each has its own worker. Beyond that, they share the workers' time. With 64 clients, each worker handles four conversations; with 256, it handles sixteen.

| Conversations | Micro, calculated total for the server, tokens/s | Micro, average per conversation, tokens/s |
|---:|---:|---:|
| 1 | 758 | 758 |
| 8 | 6 061 | 758 |
| 16 | 12 121 | 758 |
| 32 | 12 121 | 379 |
| 64 | 12 121 | 189 |
| 128 | 12 121 | 95 |
| 256 | 12 121 | 47 |

| Conditions with 64 conversations on eight RTX 5090 cards | Tokens/s for the server | Per conversation |
|---|---:|---:|
| DeepSeek-V4-Flash-REAP, 160 experts out of 256, initially empty cache, measured | 2 058 | 31.4 median |
| Micro, 8 192 tokens of history, calculated | 12 121 | 189 average |

The ratio of aggregate speeds is 5.9. To determine the actual gain, both systems need to run the same set of tasks with the same answer length, first with an empty cache, then with a history of 50 thousand tokens. For each, we will measure both the average speed and the median across conversations, as well as the proportion of correct answers.

Why do both bank sizes yield the same speed? Over 64 passes, each worker reads 128 KiB from either bank. At full load, that is about **776 thousand row requests per second and 1.59 GB/s of useful data for the entire server**. The bank grew fourfold, while the number of requests stayed the same. The speeds will match if average read latency stays the same and the same 64 passes are sufficient to produce an answer.

The effect of latency is easy to illustrate with 256 concurrent conversations. If the additional latency is 2, 5, or 10 μs, each client receives about **55, 47, or 38 tokens/s**, respectively. If only one copy of the core can run efficiently on each card, at 5 μs about 24 tokens/s per person will remain.

Two copies of the core share GPU memory bandwidth, the L2 cache, and the PCIe link. Let us take twice the speed of one copy as 100%. We will see what remains when this potential is only partially realized. In every row, the wait for data from RAM is already included in the original 1 320 μs.

| Fraction of the ideal speed of two copies | Tokens/s for the server | Average per client out of 256 |
|---:|---:|---:|
| 100% | 12 121 | 47.3 |
| 85% | 10 303 | 40.2 |
| 70% | 8 485 | 33.1 |
| 50% | 6 061 | 23.7 |

The key measurement for Micro is how long a dependent row read takes with all eight cards running, including accesses to the other processor's memory. The longer the wait for the last fragment of a row, the fewer passes remain for searching knowledge within the same millisecond.

## A Separate Case: A Dense Network with Weight Streaming

For comparison, take two dense models with 500 billion and 2 trillion parameters, using one byte per weight. In a dense model, almost all weights participate at every step. We will keep 160 GB of weights permanently on the cards, 20 GB per card. The remaining 12 GB on each card will be reserved for client caches, working buffers, and streaming in the next part of a layer. The GPUs perform the computations. Each step requires transferring 340 GB from RAM for the first model and 1 840 GB for the second.

Assume an effective rate for simultaneous transfers of large blocks from RAM of 40 GB/s per card, or 320 GB/s in total. For 500 billion parameters, the transfer takes 340 / 320 ≈ 1.06 s; for 2 trillion, it takes 1 840 / 320 = 5.75 s. Each block of weights can be applied to all clients at once. With 64 clients, the first model produces 64 tokens per step, one for each client.

Under these conditions, the weight-transfer limit is 0.94 and 0.17 tokens/s per client, respectively. This follows from the specific streaming arrangement. In the hybrid DeepSeek-R1 experiment, the experts run where their weights reside.

## The Cost of Serving Users

Even without a rental price, we can determine how much server time a million output tokens require. At a continuous output of 12 121 tokens/s, that is about 83 seconds. At 8 485 tokens/s, it is 118 seconds. At 6 061, it is 165 seconds. If there is only one conversation in the queue and nobody needs the idle workers, the same volume at 758 tokens/s will take almost 22 minutes.

All these figures concern generation. If every client sends a book and expects one sentence, a server that reads faster may be more economical. I would separately reproduce short conversations, work with long documents, and a continuous stream of requests arriving at different times.

In the last test, I am interested in how many people can simultaneously receive 30 tokens per second each. With 256 clients, that requires a total of 7 680 tokens/s. Even if the average is higher, an individual conversation may get stuck in the queue for a long time. So for each client, it is worth recording both the time to the first word and the pauses between subsequent tokens. I would start increasing the number of users until the longest pauses become noticeable to people reading the answers.

---

[Introduction](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/) · [All articles](https://talgatiko.github.io/ru/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/ru/blog/lt-lm-experiments/)

Next — [Does a Neural Network Need the Neural Network Itself?](https://talgatiko.github.io/ru/blog/lt-lm-neural-processor/)
