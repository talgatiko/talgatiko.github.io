---
title: How much does it cost to turn open language model corpora into wtable-lm
  tables?
description: How much time and money it takes to build wtable-lm tables from
  open corpora containing tens of trillions of tokens.
date: 2026-12-04
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/wtable-open-corpora.md
source_sha256: fc3f707219feda89142e7641649d980630d12bc2eca655bbe22e90d2be492d57
approval_sha256: fc3f707219feda89142e7641649d980630d12bc2eca655bbe22e90d2be492d57
translation_source_sha256: fc3f707219feda89142e7641649d980630d12bc2eca655bbe22e90d2be492d57
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# How much does it cost to turn open language model corpora into wtable-lm tables?

Open language model corpora can already be converted into wtable-lm tables at the scale of tens of trillions of tokens. According to the estimate, **FineWeb's 18.5T tokens** can be processed in **6 days for $20.8 thousand in rental costs**, while **seven corpora totaling around 42T tokens across all passes** would take **13.6 days and $47.2 thousand**. Both estimates assume eight Amazon EC2 CPU servers.

For comparison, the developers of DeepSeek-V3 estimated the cost of pretraining on **14.8T tokens at $5.33 million**, at a rate of $2 per H800-hour. The estimated cost of building a bank from FineWeb is about **0.4%** of that amount, and building seven banks costs **less than 1%**. This compares the costs of two jobs. Training a neural network that will use the tables has a separate budget. [DeepSeek-V3 technical report](https://arxiv.org/html/2412.19437v1).

## What the tables will contain

In Youngseong Kim's method, the tables store possible text continuations and scores derived from corpus statistics. For example, after the Russian phrase «вступил в» (“entered”), a table might suggest «силу» (“force”) or «должность» (“office”). Some channels account for neighboring tokens, while others capture more distant relationships or groups of words. A trained neural network takes the context into account and chooses which hints to use. In Kim's experiment, a **7.96 GiB** bank was built from **31.8 billion tokens**. [Youngseong Kim's preprint](https://www.preprints.org/manuscript/202611.3172) · [Project description](https://weights-as-code.pages.dev/) · [Repository](https://github.com/Kim-Ai-gpu/wtable-lm).

## How to build a bank in two stages

1. **Process the corpus.** Read files in batches, tokenize the text, and generate records across several channels. After duplicate records within a batch are combined, the total across channels is about **36 bytes of partial counters per input token**.
2. **Sort and merge the records.** While the program reads the next files, completed batches can be merged and counters for identical combinations added together. Rare combinations are discarded after all data for a partition has been collected, preserving combinations that occurred a few times across different files.

## Which corpora are available

| Corpus | Contents and size | License and terms |
|---|---|---|
| [Common Pile v0.1](https://arxiv.org/html/2506.05209v1) | 8 TB from 30 sources. Scientific papers, books, code, encyclopedias, educational materials, transcripts | Public domain and open licenses for individual materials. The authors described their rights checks for each source |
| [FineWeb](https://huggingface.co/datasets/HuggingFaceFW/fineweb) | More than 18.5T tokens of cleaned English-language web text. The first release contained 15T | ODC-BY 1.0 for the collection |
| [FineWeb-Edu](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu) | 1.3T tokens of educational web text. [Less stringent filtering](https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu-score-2) yields 5.4T. Both versions belong to the FineWeb family | ODC-BY 1.0 for the collection |
| [FineWeb2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) | Multilingual web text. The Russian subset contains 589 billion words, 5.82 TB of UTF‑8 text, and 1.81 TB of files | ODC-BY 1.0 for the collection |
| [Dolma](https://huggingface.co/datasets/allenai/dolma) and [Dolma 3 Pool](https://huggingface.co/datasets/allenai/dolma3_pool) | Around 3T tokens in Dolma v1.5. Dolma 3 Pool contains 9.31T tokens, including web text, PDFs, code, mathematics, and encyclopedias. Some sources are available through separate links | ODC-BY. Ai2 specifies research and educational use for Dolma 3 |
| [FinePDFs](https://huggingface.co/datasets/HuggingFaceFW/finepdfs) | Around 3T tokens from 475 million PDF documents | ODC-BY 1.0 for the collection |
| [FineMath](https://huggingface.co/datasets/HuggingFaceTB/finemath) | 34 billion tokens in FineMath-3+, including 9.6 billion in the more strictly filtered subset | ODC-BY for the collection |
| [The Stack v2 Dedup](https://huggingface.co/datasets/bigcode/the-stack-v2-dedup) | 32.1 TB of deduplicated source code in uncompressed form. Software Heritage file identifiers are used for part of the distribution | Access subject to BigCode's terms and the licenses of the source files |
| [OpenR1-Math-220k](https://huggingface.co/datasets/open-r1/OpenR1-Math-220k) | Around 94 thousand problems in the main configuration and 131 thousand examples in the extended configuration. Problems and generated solutions | Apache 2.0 according to the dataset card |

**For the first public release of a bank, I would choose Common Pile.** It includes different types of material and documentation of the rights to them. For web datasets, ODC-BY permits use and adaptation of the database with attribution. Rights to individual articles, documents, and code fragments are determined separately. When publishing a bank, it is worth keeping a manifest of corpus versions, sources, and required notices. [ODC-BY 1.0 text](https://opendatacommons.org/licenses/by/1-0/) · [How the Common Pile authors checked licenses](https://arxiv.org/html/2506.05209v1#S2).

## Converting measured CPU time into server-hours

My Go converter processed **1 GB of text in 39 minutes**, consuming **8.82 µs of CPU time per token**, including local sorting. Extrapolating the measurement gives about **2 450 core-hours per trillion tokens**. The estimate uses **EC2 i7i.48xlarge** instances with 96 physical cores at **$18.12 per hour**. The local stage assumes average utilization of 48 cores per server. [Run report](/ru/blog/deepseek-wtable/) · [AWS specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/so.html) · [Pricing reference](https://ec2calc.cloud/instances/i7i.48xlarge).

### How much data will go into the global merge

In the 1 GB run, **743 million records** remained after local aggregation. Packed at 18 bytes each, this is about **36.5 bytes per input token**. Linear extrapolation gives **675 TB for FineWeb** and **1.53 PB for seven banks**. This is the volume over the entire run. Counters can be sent for merging in batches as the corpus is read.

### How difficult is sorting hundreds of terabytes?

Comparison sorting requires on the order of **O(N log N)** operations for N records. At this scale, data is sorted in chunks in memory, and the sorted streams are merged. The time depends on the number of disk passes and transfers between servers. In GraySort, the Tencent team sorted **100 TB in 134 seconds on 512 nodes**. In CloudSort, the Exoshuffle system processed **100 TB in about 90 minutes on 40 EC2 instances**. The second result provides the estimate's benchmark of **0.60 server-hours per TB** for sorting, transfer, and merging. [GraySort results](https://sortbenchmark.org/) · [Exoshuffle report](https://sortbenchmark.org/ExoshuffleCloudSort2022.pdf).

### Duration and cost with streaming processing

Reading and sorting the next batches can run concurrently with merging records that have already been processed. The main scenario assumes that **half the duration of the shorter stage** overlaps with the longer stage. Full overlap in the table shows a lower estimate, assuming both stages maintain their speed. Actual throughput still needs to be tested on EC2.

### Estimates for all banks

For every row below, local processing is calculated with 48 busy cores per server. The number of servers is chosen according to the size of the individual run.

| Corpus | Servers | Sequential | 50% overlap | Full overlap |
|---|---:|---:|---:|---:|
| FineMath-3+ · 34 billion tokens | 1 | 2.5 h · $45 | 2.1 h · $38 | 1.7 h · $31 |
| FineWeb2 Russian · assumed 1.18T | 3 | 28.6 h · $1.56 thousand | 24.3 h · $1.32 thousand | 20.0 h · $1.09 thousand |
| FineWeb-Edu · 1.3T | 3 | 31.6 h · $1.72 thousand | 26.9 h · $1.46 thousand | 22.1 h · $1.20 thousand |
| Common Pile · 2T scenario | 3 | 2.0 days · $2.64 thousand | 41.3 h · $2.25 thousand | 34.0 h · $1.85 thousand |
| FinePDFs · 3T | 3 | 3.0 days · $3.96 thousand | 2.6 days · $3.37 thousand | 2.1 days · $2.77 thousand |
| FineWeb-Edu, extended · 5.4T | 8 | 2.1 days · $7.14 thousand | 41.8 h · $6.06 thousand | 34.4 h · $4.99 thousand |
| The Stack v2 Dedup · assumed 8.03T | 8 | 3.0 days · $10.60 thousand | 2.6 days · $9.01 thousand | 2.1 days · $7.42 thousand |
| Dolma 3 Pool · 9.31T | 8 | 3.5 days · $12.30 thousand | 3.0 days · $10.45 thousand | 2.5 days · $8.61 thousand |
| FineWeb · 18.5T | 8 | 7.0 days · $24.44 thousand | 6.0 days · $20.78 thousand | 4.9 days · $17.11 thousand |
| **Seven corpora · around 42T** | 8 | 16.0 days · $55.56 thousand | 13.6 days · $47.22 thousand | 11.2 days · $38.88 thousand |

For a single server, the global stage means combining counters from several local chunks. The same per-TB benchmark is applied to it. The row for seven corpora uses a shared fleet of eight instances that can be assigned batches from different banks. The duration assumes an evenly utilized fleet.

The calculation assumes **2 tokens per word** for the Russian subset and **4 bytes of uncompressed text per token** for code. These factors are only used for a rough estimate. For Common Pile, a pass over 2T tokens is used as a scale scenario comparable to the published training budget for Comma v0.1-2T. A separate pass over all source documents needs to be recalculated for the chosen tokenizer. OpenR1 requires a measurement of example lengths, including solutions. Token counts in dataset cards may also change after retokenization.

For separate banks of **FineWeb, the Russian subset of FineWeb2, FinePDFs, FineMath, Dolma 3, Common Pile, and the code collection**, the calculation gives **1.53 PB of partial counters across all passes**. Local processing is equivalent to about **2 145 server-hours**, with global merging adding another **920 server-hours** when run separately. With half the merge time overlapping, the eight-machine fleet incurs approximately **2 606 billable server-hours**, or **13.6 days and $47.2 thousand**. The total includes a hypothetical pass over the entire deduplicated code collection, assuming the necessary rights, access to the files, and the assumed token density. Different datasets may contain the same documents. The 42T figure is the volume of separate passes; the token count after deduplication across sources still needs to be measured. FineWeb-Edu and earlier Dolma releases can be used for separate comparisons. They are not added to this total.

## How much RAM and NVMe are needed for batch processing?

The working budget is **around 0.8 TiB of RAM and up to 4 TB of temporary NVMe storage per server**. Across eight machines, this is approximately **6.1 TiB of RAM and 32 TB of temporary NVMe storage**. The budget assumes bounded queues and offloading excess counters for unfinished partitions to S3. Linear estimates put the additional storage for completed banks at **around 5 TB for FineWeb** or **11 TB for seven corpora**. S3 storage and billable data transfer are charged separately. [AWS specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/so.html) · [S3 pricing](https://aws.amazon.com/s3/pricing/).
