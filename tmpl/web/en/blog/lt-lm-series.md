---
title: LT-LM. What Next-Generation Neural Networks Could Become
description: LT-LM research into a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-series.md
source_sha256: 95abe9c8e6cd51fdf0f4c0b0bc6e1a4defac7e392bd962a8dac9afb33a183063
approval_sha256: 95abe9c8e6cd51fdf0f4c0b0bc6e1a4defac7e392bd962a8dac9afb33a183063
translation_source_sha256: 95abe9c8e6cd51fdf0f4c0b0bc6e1a4defac7e392bd962a8dac9afb33a183063
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# LT-LM. What Next-Generation Neural Networks Could Become

[Introduction. How Small Can Artificial Intelligence Be If It Has Access to All Knowledge?](https://talgatiko.github.io/ru/blog/how-small-can-ai-be-with-all-knowledge/)

How little computation would it take to solve a problem if the necessary knowledge were prepared in advance? In these nine articles, I explore one possible way to test this. A compact computational core works with a large memory from which it can retrieve both information and learned ways of acting as it solves a problem.

I am equally interested in three outcomes. Will it be possible to solve problems faster? Will different developers be able to release compatible cores and banks independently? And how much accumulated experience will I be able to preserve when I replace the neural network itself?

## Articles in the Series

**[1. Can a Neural Network’s Knowledge Be Separated from Its Computational Part?](https://talgatiko.github.io/ru/blog/lt-lm-separate-knowledge/)**

Why two correct census figures can yield a wrong answer, and how a network might spot the catch on its own.

**[2. How Much of a Neural Network’s Knowledge Can Be Moved into Tables?](https://talgatiko.github.io/ru/blog/lt-lm-knowledge-tables/)**

In one DeepSeek experiment, the optimum was around a quarter of the parameters being allocated. In another, memory accounted for four fifths of the model. How can these results be reconciled?

**[3. Can You Use DeepSeek’s Knowledge by Building Your Own Small Neural Network?](https://talgatiko.github.io/ru/blog/lt-lm-deepseek-memory/)**

An experimental design using two ready-made Flash tables and a dense network with 3 billion parameters. How can knowledge from the bank be distinguished from hints supplied by the teacher?

**[4. A Neural Network That Fits in GPU Registers](https://talgatiko.github.io/ru/blog/lt-lm-gpu-registers/)**

What happens if we start the design with 21 MiB of registers and see how many compute units can be linked into a single network.

**[5. A Thousand Tokens per Second on a Home Graphics Card](https://talgatiko.github.io/ru/blog/lt-lm-home-speed/)**

Whether 15 microseconds is enough for a pass, and when memory prefetching will help.

**[6. Can Neural Network Training Be Sped Up Hundreds of Times?](https://talgatiko.github.io/ru/blog/lt-lm-training/)**

How much time initial training takes, and what changes when just one line of documentation needs correcting.

**[7. Terabytes of Knowledge and Hundreds of Users. An Artificial Intelligence Server](https://talgatiko.github.io/ru/blog/lt-lm-multiclient-server/)**

Why generating for 256 people simultaneously could require a server to use almost all its experts, even though an individual token needs only eight.

**[8. Does a Neural Network Even Need the Neural Network Itself?](https://talgatiko.github.io/ru/blog/lt-lm-neural-processor/)**

What remains on the chip if even the choice of the next operation is handed over to memory.

**[9. Banks of Knowledge and Intellectual Abilities as an Industry in Their Own Right](https://talgatiko.github.io/ru/blog/lt-lm-knowledge-banks/)**

Who will be able to publish, verify, and update banks, and what a person will want to keep ten years from now.

[Appendix. A Program of 21 Experiments](https://talgatiko.github.io/ru/blog/lt-lm-experiments/)
