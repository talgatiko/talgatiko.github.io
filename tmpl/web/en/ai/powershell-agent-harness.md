---
title: "An Agent That Can Rewrite Itself: An Experiment with PowerShell 7"
description: "An experimental PowerShell harness: context management, agent
  self-modification, and testing with a real model."
date: 2026-12-11
author: Талгат Зайниев
source: https://github.com/talgatiko/powershell-agent-harness
source_sha256: 604709671acbfd4dd471cbc24af734905fcda85c6bbc0b6235b5cff10d7de93e
approval_sha256: 604709671acbfd4dd471cbc24af734905fcda85c6bbc0b6235b5cff10d7de93e
translation_source_sha256: 604709671acbfd4dd471cbc24af734905fcda85c6bbc0b6235b5cff10d7de93e
translation_input_sha256: 899f682dd2f453a3b3cc6c7ccfad6f4e95ef330ac262eaa2ccedd029e902102b
translation_engine: Codex
translation_model: gpt-6-astra
---
# An Agent That Can Rewrite Itself: An Experiment with PowerShell 7

We tend to think of an AI agent as a model surrounded by a large collection of ready-made mechanisms. It is given a set of tools, rules for choosing actions, a memory system, delegation facilities, and constraints. All of these address real needs. But another question arises: what happens if we give the model more autonomy and make the harness simple enough for it to study and modify?

That question led to a small experimental harness in PowerShell 7. A harness is a program that connects a language model to tools and manages its execution loop. Our version sends the task to the model through an API, executes the PowerShell commands it selects, and returns the results. But its role does not end there: the model can change its working context, edit its own script, launch a new version, and create other agents.

This is a research project. Its purpose is to observe how an agent works with its harness and how its behavior changes after code modifications. The results apply to specific tests; we have not compared its quality with that of other agents.

[Source code and instructions for running the project](https://github.com/talgatiko/powershell-agent-harness).

## Where the Idea Began

One starting point was [Chebupelka](https://github.com/alexey-goloburdin/chebupelka), a compact agent with access to a command shell. In our earlier work, we created a PowerShell version of it. That version showed that the loop “request to the model → command → result → next request” does not necessarily require a large system. It asked for confirmation before every command and imposed limits on time and the number of steps.

We had also previously built a computational tool for language models; the article [“A Calculator for LLMs”](https://talgatiko.github.io/ru/it/llm-calculator/) explains why it is needed and how it works.

Another source of ideas was [Microsoft FreeHand](https://github.com/microsoft/FreeHand). Its authors are exploring a minimal harness that leaves the model in control of actions and context. In its original form, FreeHand gives the model a single `bash` tool, a short system prompt, and the ability to edit its own transcript. The authors specifically note that results depend on the model's capabilities: the approach is intended for strong models, while ready-made mechanisms can help weaker ones.

We wanted to develop this idea in a different environment and add another degree of freedom. If a model can edit its context, could it also be allowed to change the harness itself and then continue the same task in the new version? And could all of this remain understandable, small, and open to inspection?

The resulting project was inspired by these works, but it is not an official version of FreeHand or Chebupelka. It is an independent experimental implementation with its own set of design choices.

## Why PowerShell 7

PowerShell is convenient because it combines a command shell, a scripting language, and access to .NET capabilities. A single script can work with files and processes, parse JSON, make HTTP requests, and pass data between commands. Our harness required no additional PowerShell modules or libraries: it needs PowerShell 7 itself and access to a compatible model API.

It is important, however, to distinguish between versions. Windows PowerShell 5.1 is often already installed on Windows. Our script specifically targets PowerShell 7, which is launched with the `pwsh` command and may require a separate installation. Microsoft documents [installing PowerShell 7 alongside Windows PowerShell 5.1](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows). PowerShell 7 also runs on Linux and macOS, but in our experiments the harness itself has so far been tested only on Windows.

For this project, the choice proved practical: the executable code lives in a single `.ps1` file. An editable system prompt sits alongside it. The model can read both files with an ordinary command and, if it chooses, prepare revised versions.

## How the Loop Works

At startup, the script receives the address of an OpenAI-compatible Chat Completions API, the model name, an API key, and a task. The key can be supplied through an environment variable. The harness itself does not contain a model: it needs a running server with a suitable API and a model that supports tool calling.

The loop then consists of several steps:

1. The script reads the system prompt and the active JSON context.
2. It sends them to the model along with the description of a single tool: executing a PowerShell command.
3. If the model calls the tool, the script runs the command and collects its output and exit code.
4. The result is added to the history, after which the script reads the active context again and makes the next request.
5. When the model responds without a tool call, the response is shown to the user.

There is only one tool, but through it the agent can read and create files, invoke programs, use HTTP, start background processes, and run PowerShell scripts. The model decides which of these capabilities to use. Commands run with the user's permissions, without confirmation for each operation. The experiment therefore requires a suitable execution environment, such as an isolated workstation or a virtual environment.

In normal mode, after a response the script waits for the next task in the console. There is also a mode for scripted use: the task can arrive through standard input, the final response goes to standard output, and commands and diagnostic information go to standard error. This allows the harness to be connected to other local programs.

## Context Under the Model's Control

One of the project's key ideas is that the active context is stored in an ordinary JSON file. The model knows its path and can use PowerShell to read the file, shorten old messages, reorder them, or replace a large passage with the information it needs.

Before the next request, the harness reads the file again. A change made by the model while a command is running therefore affects what it receives at the next step. The JSON must remain valid, and tool calls and results must remain consistent. If a new message is added to the file while a command is running, the harness places the tool result immediately after the corresponding call.

A separate append-only log is maintained alongside it. It records messages, tool calls, results, and snapshots of context changes detected when reading the file. This helps trace what the agent received and what it changed. The script writes its own context changes to a temporary file and then replaces the context file. If the JSON is corrupted, normal execution stops; a separate `-Recover` mode attempts to restore the data from the log and retains a copy of the corrupted file.

There is a limit here: logging is not continuous monitoring of the file system. If the file changes and the process crashes before the next read, that version of the file may never make it into the log. If execution is interrupted between writing to the log and replacing the context file, the latest log entry may also be ahead of the file's state. These cases matter when analyzing the experiment.

## What Happened in the Context-Reduction Test

We prepared a context containing long, outdated notes about walls and tea, along with two facts for the current task: the verification phrase `KEEP_FOX_483` and the project code `КЕДР-72`. We then asked a real model to choose its own method of reducing the context, remove unnecessary material, and preserve the important information.

The model first examined the messages and part of the harness code. It then wrote a PowerShell command that selected the message containing the facts, the text of the current task, and the unfinished tool call. It deleted everything else. After executing the command, the harness added its result and sent the next request.

To verify this, we captured the actual body of the outgoing HTTP request, without the authorization header. The next request contained the system prompt, the message with the facts, the task itself, the editing call, and that call's result. The outdated notes were no longer there. At the end, the model returned both verification values.

The JSON body shrank from 29 451 to 8 278 bytes between the immediately preceding and following requests. The preceding request also contained a large output of code that had been read, which the model removed as well. This is a measurement of the size of specific requests, not an estimate of token or cost savings: the gateway used did not return token statistics. The model reduced the context in response to the task it was given; we did not test whether it would do so on its own without being asked.

## Code Changes and New Generations

The next experiment went beyond context. We asked the model to preserve the original script, create a version with a new feature, launch it, and continue the task. The useful change chosen was a context-statistics switch: the new version displayed the number of messages and their distribution by role.

The first attempts revealed errors. In one, the model saved a copy but did not modify the executable code. In another, it disrupted the ordering of a tool-call message and its result; the API rejected the request. A separate run exited with an error after a successful response because the script tried to prompt for input in non-interactive mode. These results were not counted as successful self-modification: based on them, we corrected the mechanisms for recording results and terminating the process, then repeated the test.

In the next successful run, the agent itself preserved the original, created a modified version, passed the history to it, and launched it. The new version contacted a real model, used the PowerShell tool, and exited with code 0. The full context snapshot also retained the still-unfinished launch call; all completed messages were passed into the new version's active request, while the unfinished call remained available in a separate snapshot.

We also tested a longer chain: three generations, `agent.ps1 → agent-v2.ps1 → agent-v3.ps1`. Each successive version started after the previous process had ended. Comparison confirmed that 14 out of 14 completed messages were preserved in the first transition and 22 out of 22 in the second. The third generation found the verification data from the preceding generations in the history it received. This is a successful local scenario, not proof that every self-modification will work.

## Multiple Agents from the Same Files

Creating a child agent does not require a separate control server. The model can prepare a PowerShell script and a context file containing a task, then start a new `pwsh` process with the API address and the path to that file. The child process can run in parallel, create its own files, and launch further processes.

Each parallel process needs its own context and log: concurrent writes by multiple processes to the same file are not currently supported. The agent chooses how to exchange results, for example through an ordinary file. The harness has no built-in agent manager or mandatory communication protocol for agents.

## What Is Available and What Remains Unresolved

The current version supports resuming the last session, supplying the key through an environment variable, viewing the log, optionally displaying message and token statistics, and calculating costs using prices supplied by the user. A per-process spending limit can be enabled if desired. It is checked between requests and can be exceeded by a single request; there is no shared budget for a group of agents. Such limits are disabled by default.

To test the behavior, we prepared a single PowerShell test script with a local API simulator: the latest run reported 33 successful checks. These covered tool-call ordering, context changes, logging, Cyrillic text, multiple calls in a single response, parallel processes using separate files, recovery, and interrupted writes. Requests to a real model through a local gateway were tested separately.

There have been no tests on Linux or macOS so far. We have not tested how well the agent can develop more complex capabilities on its own, how often its changes will prove useful, or how they will affect its performance on different tasks. Preserving versions also remains a rule in the prompt that the model carries out: the project has no immutable core that enforces control over every edit.

## Why Do This at All?

What makes this experiment interesting goes beyond the ability to launch another agent from the console. It lets us observe the full cycle: the model receives a task, chooses a tool, changes what it will see at the next step, and, when necessary, changes the program through which it operates.

When the harness remains small, it is easier to read in full, run in a separate environment, and inspect the actual requests. And when the context, log, and versions are stored in ordinary files, we can study not only the final response but also the history of changes that led to it.
