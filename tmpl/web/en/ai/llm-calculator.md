---
title: A Calculator for LLMs
date: 2026-11-03
description: A proposal for a standard algorithmic computing tool for language
  models and a working calculator written in Go.
source: https://github.com/talgatiko/llm-calculator
author: Талгат Зайниев
source_sha256: 9caf9e37d0d966b668e189529f0db666ea99a36c7a9b1ed3d9a7d3cb40617d79
approval_sha256: 9caf9e37d0d966b668e189529f0db666ea99a36c7a9b1ed3d9a7d3cb40617d79
translation_source_sha256: 9caf9e37d0d966b668e189529f0db666ea99a36c7a9b1ed3d9a7d3cb40617d79
translation_input_sha256: 42188ca384333844cb60e60df70c652f4e32dc533aee34921cdc80f984e42cc9
translation_engine: Codex
translation_model: gpt-6-astra
---
# A Calculator for LLMs

Ask a language model to name a random number. Repeat the request many times, and it may turn out to have favorite numbers. Ask it to count the letters in a word or perform a calculation, and another question arises: did it actually carry out the required operation, or did it give an answer that looks appropriate?

We created calculators and computers to delegate this kind of work to them. We use them ourselves, yet for some reason we expect a large language model—an LLM—to manage without these tools. And when it makes a mistake, we discuss its inability to solve a problem that an ordinary program has long been able to solve.

**It is reasonable to demand an exact result from an LLM. It is foolish to insist that it obtain that result without a suitable algorithmic tool.** If we want a result, we should give the model a means of obtaining it.

## Randomness Turned Out to Have Favorites

In an experiment by S. Anand, models were asked to choose a number from 0 to 100 while the generation temperature varied from 0 to 1. GPT-3.5 Turbo most often produced 47, Claude 3 Haiku favored 42, and Gemini 1.0 Pro favored 72. Numbers ending in 0 or 5 were rare. These are observations about particular models under the conditions of a 2024 experiment, not timeless properties of these model families. But they illustrate the problem well: asking for a random number does not, by itself, ensure the required distribution. [Experiment and source code](https://sanand0.github.io/llmrandom/).

In *Large Language Models Are Bad Dice Players*, published at ACL in 2026, researchers tested 11 models on 15 probability distributions. They compared generating a thousand values in a single response with making a thousand independent requests for one value each. In the second mode, 10 of the 11 models failed the statistical test for every one of the 15 distributions. This is the result of a particular test; the authors explicitly recommend external tools where statistical guarantees are required. [Paper and results](https://aclanthology.org/2026.acl-long.1051/).

For practical work, this is enough to choose a different approach. If a random sample is needed, call a random number generator with the required parameters. If something needs to be counted, perform the count. Asking the model to “try to be more accurate” is no substitute for an algorithm.

## Why Can a Human Reach for a Calculator While a Model Must Do the Math Itself?

An engineer uses calculation software. An accountant uses a spreadsheet. A programmer calls a library sorting function. We do not consider their work inferior because they used a ready-made tool. On the contrary, we expect them to choose an appropriate method and obtain a reliable result.

The same arrangement should apply to a language model. It understands the request and determines what data is needed and which operation should be performed. An algorithmic assistant takes that data, performs the operation, and returns the result. The model uses it in its subsequent work and explains it to the user.

There is value in studying what a model can do on its own. But in everyday work, requiring it to do without a computing tool makes the task artificially harder. The user needs a correctly calculated percentage, a sorted list, or the right date. Why force the model to reproduce internally something that is already available in an existing program?

**A model must be able to formulate a computational task and use the result of its execution.** It remains responsible for the correctness of the input data and the chosen operation: a calculator will faithfully evaluate even an incorrectly formulated expression. This is precisely why the original expression must be passed to it in full, without the model calculating individual parts beforehand.

## An Algorithmic Assistant

I call this tool a calculator, although its capabilities should extend beyond arithmetic. It can calculate percentages, round numbers, process strings, count letters, sort lists, convert units, work with dates and time zones, and generate random numbers. It is a general-purpose executor of predefined formal functions.

The inputs and rules must be clear for every operation. What counts as a character? How should rounding work? What should happen when a month is added to a date if the next month has no such day? The model should select the appropriate rule and pass it along with the data, and the program should execute it.

Of course, an assistant can write a small program and run it. When no ready-made function exists, that is a useful approach. But there is no need to write fresh code for every letter count or unit conversion. A function that has already been tested can be reused. A fix to a shared tool will also help the next time it is called.

The calculator should return the result, information about the operation performed, and an explicit error if the request cannot be executed. Exact values and approximations should be distinguished. The model then has an actual response from the tool to rely on.

## Such a Calculator Can Already Be Built

[Source code and a skill for using the calculator](https://github.com/talgatiko/llm-calculator) · [Download the Windows version](https://github.com/talgatiko/llm-calculator/releases/tag/v2.0.0).

We built a working version in Go. It supports exact rational fractions, rounding, text, lists, units of measurement, calendar operations, time zones, and random numbers. A single computing core is accessible from the terminal and through MCP—an interface for connecting tools to an assistant.

For example, it counts the letter `r` in `strawberry`, returns an exact fraction when adding fractions, marks a root's value as approximate, and reports an error on division by zero. We tested its operation and its connection to an assistant. This is a concrete implementation of the proposal; how consistently the model chooses to use the tool on its own requires separate testing.

I would like such an assistant to become a standard part of how LLMs work. With familiar functions and agreed-upon rules that carry over from one application to another.

The next step is to train the model to use it from the outset: recognize a suitable task, choose a function, pass the arguments, and incorporate the returned result into its response. Closer integration could also be explored, including representations of tools at the embedding level. This is a direction for future development; for now, our prototype provides an external computing tool.

We have already learned to extend our own abilities with software. We should organize the work of language models in the same way. If a task can be reliably performed by an existing algorithm, knowing when to call on it should be considered a normal part of intelligence.

## Further Reading

- [Large Language Models Are Bad Dice Players, ACL 2026](https://aclanthology.org/2026.acl-long.1051/) — a study of generating random values from specified distributions, with descriptions of the protocols and statistical tests.
- [LLMs have favorite numbers, S. Anand](https://sanand0.github.io/llmrandom/) — visualizations of response distributions from three models, with a link to the experiment's code.
- [Deterministic or probabilistic? The psychology of LLMs as random number generators, 2025](https://arxiv.org/abs/2502.19965) — the primary research cited by popular articles about models' “favorite numbers.”
- [Why Do Many Large Language Models Give The Same Answer To This “Random” Number Query?, IFLScience](https://www.iflscience.com/why-do-many-large-language-models-give-the-same-answer-to-this-random-number-query-79966) — a popular article about the number 27. In the editorial test it describes, the chatbots were specifically asked to “guess a number from 1 to 50”; this is useful to bear in mind when reading it.
- [AI-rithmetic, 11 February 2026](https://arxiv.org/html/2602.10416v1) — GPT-5, Claude Opus 4.1, and Gemini 2.5 Pro were tested on 10 000 addition problems involving numbers from 1 to 100 digits long. Accuracy declined as the numbers grew longer; Gemini with code execution performed better, and the remaining errors occurred when it skipped calling the tool or incorrectly copied its response.

- [“Close enough?” An investigation into multiplication errors in LLMs, 28 October 2026](https://arxiv.org/html/2610.38634v1) — a preprint on testing small models on 16 991 multiplication examples without tools and with short answers. Gemma 4 E2B correctly solved 40% of 8100 examples of multiplying two two-digit numbers; this is a result for a particular small model and testing mode.

- [SyntaxBench, 2 October 2026](https://arxiv.org/html/2610.03329v1) — a preprint on testing eight open models on character counting and other string operations. For example, Gemma 4 31B counted 11 characters in `undeclared` instead of 10: even with high accuracy on many short tasks, individual errors remained.
