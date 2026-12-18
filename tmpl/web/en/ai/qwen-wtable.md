---
author: Талгат Зайниев
description: An external wtable-lm bank for a pretrained Qwen, table-based
  hints, draft token sequences, and an adapter experiment.
title: Can wtable-lm tables be connected to a pretrained Qwen?
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/qwen-wtable.md
date: 2026-12-05
source_sha256: be5ee19f94132d0ea4a0b56480330e3563959d530a70996c7e2de52a84fce5a7
approval_sha256: be5ee19f94132d0ea4a0b56480330e3563959d530a70996c7e2de52a84fce5a7
translation_source_sha256: be5ee19f94132d0ea4a0b56480330e3563959d530a70996c7e2de52a84fce5a7
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Can wtable-lm tables be connected to a pretrained Qwen?

In Youngseong Kim’s work on wtable-lm, a language model receives hints from external tables. The program computes patterns in texts in advance and records which tokens often follow a given context. For example, after “entered into,” a table might suggest “force” and “office,” while the rest of the phrase helps select the continuation. Kim trained a small neural network to use such hints. I propose testing whether the same type of memory can be given to an already trained general-purpose model, such as **Qwen4-35B-A3B**. [Youngseong Kim’s paper](https://www.preprints.org/manuscript/202611.3172), [Qwen model card](https://huggingface.co/Qwen/Qwen4-35B-A3B).

My hypothesis is that a medium-sized Qwen that can run on a home computer, combined with a terabyte-scale wtable-lm bank, could produce answers comparable in quality to those of the largest models. The pretrained Qwen can be reused, changing the domain-specific bank as new materials become available. I assume that building and updating such tables could cost thousands of times less than fully training a large neural network. This estimate concerns preparing the bank for an already trained Qwen.

According to a calculation based on a benchmark of the Go converter, building a bank from **18.5 trillion FineWeb tokens** would cost approximately **$20.8 thousand**, while building banks for **seven corpora totaling around 42 trillion tokens across all passes** would cost **$47.2 thousand** in CPU server rental. [Calculation of bank construction costs](https://talgatiko.github.io/ru/blog/wtable-open-corpora/)

DeepSeek-V3’s own report estimates pretraining at **$5.328 million**, and the entire training cycle described at **$5.576 million**, at a rate of $2 per H800-hour. Against this benchmark, the estimated FineWeb build cost is about **0.4% of the pretraining cost**, and that of the seven banks is **less than 1%**. Testing the hypothesis of a thousandfold saving will require comparing the resulting system’s quality and actual costs. [DeepSeek-V3 technical report](https://arxiv.org/html/2412.19437v1)

An example of an even larger model is **Qwen4-Max with 2.4 trillion parameters**, of which **71 billion are activated per token**. Alibaba confirms these specifications in its official announcement. I have not yet found a confirmed public figure for this model’s training cost. The calculation requires the active parameter count, training volume, and actual cluster throughput, so the budget cannot be obtained simply by multiplying DeepSeek-V3’s cost by the ratio of the models’ total sizes. [Official Qwen4-Max announcement](https://data.alibabagroup.com/ecms-files/1532295521/cecc5998-4c9c-4267-9e18-dafbfe2aa10f/%5BPress%20Release%5D%20Alibaba%20Unveils%20Qwen4-Max.pdf)

## How Qwen and wtable-lm tables work

Qwen3.8-Flash-Next and Qwen4-35B-A3B use short token combinations to access learned vectors. At the second decoder layer, both models compute bigram and trigram hashes from the current token and its immediate predecessors. They use these keys to retrieve table rows and add the resulting signal to the internal representation of the text. In Qwen4, 16 rows are read for each token: eight for the bigram and eight for the trigram. In the vLLM implementation, Qwen4’s table in FP8 format occupies about 20.5 GB and can reside in RAM. [Qwen3.8-Flash-Next model card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8), [Qwen4 architecture](https://huggingface.co/blog/qwen4), [vLLM implementation](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b).

| System | What the table stores | How the model uses the result |
| --- | --- | --- |
| Qwen3.8-Flash-Next | Learned vectors for bigrams and trigrams, around **51 billion parameters** | Adds a signal to the second decoder layer |
| Qwen4-35B-A3B | Learned vectors of the same type, around **20.5 billion parameters** | Adds a signal to the second decoder layer |
| wtable-lm | Explicit candidate tokens and statistics for scoring them. The bank can be computed from a selected corpus | Converts candidates into vectors for an internal layer and adds their scores to the output token scores |

In wtable-lm, it is possible to see which continuations the bank suggested and which channel supplied the hint. With a pretrained Qwen4, I would first test a direct adjustment to the output scores. This would allow the external bank to be connected without fine-tuning the model. [wtable-lm preprint, sections 3 and 4](https://www.preprints.org/manuscript/202611.3172).

## What the 18 wtable-lm channels contain

| Group | Channels | What they suggest |
| --- | --- | --- |
| N-grams | 5 | Frequent continuations after the last 1–5 tokens |
| Skip-grams | 3 | Continuations based on earlier tokens with gaps between them |
| Clusters of similar tokens | 2 | Continuations based on groups of tokens used in similar ways |
| Concepts | 2 | Continuations based on relationships between groups of tokens |
| Rules | 2 | Specified continuations for phrases and facts. Rules can be changed during operation |
| Current document | 4 | Two channels look for what previously followed a similar passage. Another accounts for recent tokens, while the last lowers the scores of nearby repetitions |

The first 14 channels use tables. The last four compute hints from the portion of the document already read. At each step, the channels propose options for **one position**. After a token is selected, the search repeats with the updated context. [wtable-lm preprint, section 3 and table 1](https://www.preprints.org/manuscript/202611.3172), [channel code](https://github.com/Kim-Ai-gpu/wtable-lm/blob/main/wtable/sparse_engine.py).

## One harness for different models

A harness is a program that connects the bank to the language model. Using the text written so far, it builds keys for different channels, requests candidates, and can see where each hint came from. The four current-document channels can be computed directly in the harness. This search works the same way for different models. What to do with the results depends on access to the model.

- **Through a text API**, the harness can decode tokens into readable options and pass them in the request or in a tool response. For example, the model will see several continuations of a legal formula and can choose the one that fits the meaning of the entire sentence. In a standard API call, the hint is available to the model from the start of the response. Updating it during generation requires another exchange with the model.
- **With access to the decoder**, Qwen calculates its own next-token scores at every step. The harness processor adds an adjustment to the bank’s candidates, and the decoder then selects a token using the final scores. Here, the harness author sets the strength of the hint. To work directly with token IDs, the bank must be built using the same tokenization as the model. A score processor of this kind is supported, for example, in vLLM. [vLLM documentation](https://docs.vllm.ai/en/latest/features/custom_logitsprocs/).

For the first experiment, I would build a bank with the Qwen tokenizer and host it locally. The strength of the table-based adjustment can be tuned on a separate dataset. A close precedent is kNN-LM, whose authors connected an external datastore to a pretrained model and changed continuation probabilities without fine-tuning. There, hints were retrieved by similarity between neural representations; here, they would come from a statistical table. [kNN-LM paper](https://arxiv.org/abs/1911.00172).

## From the request to the next token

Consider the setup in which the harness applies an adjustment immediately before token selection. Suppose the request ends with the words “The agreement enters into.”

1. **Preparing the request.** The engine formats the conversation using Qwen’s template and splits it into tokens. The harness receives the same sequence, builds keys from its ending, and prepares the state of the channels that look for repetitions in the current text.
2. **Prefill — processing the request.** Qwen processes the request positions in large blocks. First, token IDs are converted into vectors. At an early layer, the model adds a signal from its own learned n-gram table. Subsequent layers gather information from preceding positions, while the router in the MoE blocks selects experts to process each token. The engine stores the keys and values for the attention layers and the state of the recurrent layers. The output at the last position already provides scores for the first response token. [Qwen4 architecture](https://huggingface.co/blog/qwen4)
3. **Selecting the first token.** While Qwen processes the request, the harness can already search the external bank for continuations of “enters into.” The keys depend on known tokens, so the search does not need to wait for the output of the last layer. Before token selection, the decoder receives Qwen’s scores and the table-based adjustment. Suppose that, based on the final scores, it selects a token that begins the word “force.”
4. **Decoding — continuing the response.** The selected token becomes Qwen’s next input. The model processes it using the stored state, reads its own n-gram table for the new position, and calculates the next scores. At the same time, the harness shifts the context by one token, updates the current-document channels, and requests new hints. The decoder again combines the scores and selects a continuation. The cycle ends at an end token or when the response limit is reached.

In the other two setups, the bank’s connection point changes. With a trainable adapter, the hint must be available by the internal layer where the adapter introduces it into the computation. When verifying a draft, the harness makes several sequential requests to the bank in advance and proposes a sequence. Qwen evaluates several positions at once. The engine continues generation from the accepted prefix and discards the state of the rejected tail. It is therefore useful to measure time to first token and average time per subsequent token separately.

## A first experiment with Qwen4

I would compare **two runs of Qwen4-35B-A3B** with identical weights, generation settings, and tasks. Qwen4’s built-in n-gram memory operates in both runs. Only the connection to the external bank changes.

| Run | What is connected |
| --- | --- |
| Control | Standard Qwen4 with its built-in memory |
| With an external bank | The same Qwen4 with a table-based adjustment to the output scores, without fine-tuning |

One domain-specific bank is enough to begin with. Test documents must be held out before the bank is built. I would measure continuation prediction accuracy on these texts, the quality of answers to domain-specific questions, the proportion of steps with a bank hit, and latency per token. This would show whether a replaceable bank improves a model that already uses n-gram memory, and how much time that improvement takes.

## Can the bank prepare draft sequences?

In Qwen4, the MTP module proposes several consecutive tokens, and the main model verifies them in one pass. A wtable-lm bank could be tested as another source of drafts. The harness selects one of the table’s candidates, appends it to a temporary context, and queries the bank again. This produces a sequence that the decoder passes to Qwen4 for batch verification. With greedy generation, the model accepts the matching beginning of the sequence. At the first mismatch, it outputs its own token and continues from there. For example, from the draft “force from January,” it might accept “force from” and then choose a different month. [MTP in Qwen4](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b), [a similar approach using suffix lookup](https://docs.vllm.ai/en/stable/features/speculative_decoding/suffix/).

This verification requires access to the generation engine. The harness prepares a sequence, Qwen computes scores for its positions in one pass, and the decoder compares the proposed tokens with Qwen’s choices. I would conduct the first experiment using greedy token selection. On the same requests, I would compare ordinary generation, the built-in MTP, and drafts from the bank. First, I would check that the output tokens match ordinary generation. Then I would measure time per output token, including all bank accesses. The number of tokens accepted per verification would help explain where time was gained or lost.

## Fine-tuning Qwen to use hints

After the first experiment, I would freeze Qwen’s main weights and add LoRA — small trainable additions to the model’s layers. A separate block is also needed to pass the retrieved candidates, their scores, and match features to the model. One way to do this is to represent the retrieved tokens as vectors and add them to one of the layers through a trainable mechanism that regulates the strength of the hint. In Kim’s work, the tables also feed a signal into the network and influence next-token scores at the output. [LoRA paper](https://arxiv.org/abs/2106.09685), [wtable-lm design](https://www.preprints.org/manuscript/202611.3172).

During fine-tuning, I would show the model different situations: the table suggests an exact match, provides several plausible continuations, or finds nothing useful. The goal is to teach Qwen and the adapter together to take the hint into account when it agrees with the rest of the context. After training, candidates would still come from the external bank. This would make it possible to test whether the learned skill transfers to a new bank of the same format, such as tables for another domain.

To find out whether the fine-tuned model uses the tables, I would test the same adapter twice on the same tasks. In the first run, it would receive hints; in the second, the hint input would remain empty. If accuracy is higher with the bank, it would be worth replacing it with a second domain-specific bank and repeating the experiment on tasks from the new domain with the same adapter weights.

## Conclusion

For me, the main question is whether an already trained model’s specialization can be changed simply by replacing the bank. In Youngseong Kim’s experiment, a network with 103 million parameters and tables predicted words better on held-out FineWeb-Edu texts. A pretrained Qwen already has its own language memory. What an external bank adds to it can be determined on a specific task. For example, would a model with tables built from technical documentation reproduce command names more accurately and correctly select them for the task described by the user? These are two different tests. [Youngseong Kim’s results](https://www.preprints.org/manuscript/202611.3172)

One could start with one Qwen, one bank, and an adjustment calculated by the harness. If the improvement depends on context, the next experiment would be to train an adapter to determine when the hint should be trusted. The result I find most interesting is training a model once to read such tables, then improving its answers in a new domain by replacing only the bank. A separate opportunity arises where the model already answers correctly. If the table predicts several consecutive tokens in advance, Qwen may produce the same answer in less time. For the first result, the measure would be answer quality after changing the bank; for the second, time per token with matching output.

The scale of the economic benefit can be tested by measuring three quantities on one system: answer quality, generation speed on home hardware, and the actual cost of preparing and updating the bank.
