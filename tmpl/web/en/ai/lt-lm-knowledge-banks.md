---
title: Banks of Knowledge and Intellectual Abilities as an Industry in Their Own Right
description: An LT-LM study of a compact computational core and trainable memory.
date: 2026-12-17
author: Талгат Зайниев
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/lt-lm-knowledge-banks.md
source_sha256: c7dec23db8d14fcd9a12e38d79d4029218baf50c57a6d7d501f6f9e4a5265788
approval_sha256: c7dec23db8d14fcd9a12e38d79d4029218baf50c57a6d7d501f6f9e4a5265788
translation_source_sha256: c7dec23db8d14fcd9a12e38d79d4029218baf50c57a6d7d501f6f9e4a5265788
translation_engine: Codex
translation_model: gpt-6.1-sol
translation_author_approval: not_claimed
---
# Banks of Knowledge and Intellectual Abilities as an Industry in Their Own Right

*LT-LM. What the next generation of neural networks could become · Article 9*

A new version of a library usually comes with documentation and a changelog. I would like to see one more file on the download page. It would contain everything the developers taught a neural network while preparing that version. Could I install that file locally if I use a completely different neural network?

There are three participants in this task who may never meet. The first developed a small network capable of repeatedly accessing external memory. The second prepared a bank of trained parameters for their library. The third is me. My project contains decisions that the first two know nothing about. And I want all three parts of the system to work together.

## What I will install on my computer

First, let us agree on the main condition. **When a bank is connected, the weights of the core and the reading module remain unchanged.**

I connect general knowledge, mathematics, programming, enterprise documentation, and a personal bank to a single core. In my example, together they occupy 825 GB.

On one pass, the core might access the programming bank; on the next, it might find a replacement for a deprecated function in the documentation. From the personal bank, it will learn why I once rejected a similar replacement in this project. It will turn to mathematics if the change affects calculations.

In such a system, the query determines both the bank and the record within it. If one row is selected per pass, connecting five banks will not, by itself, increase the number of reads fivefold. The benefit depends on how accurately the core selects the source. To test this, I would give it documentation for two incompatible versions of a library at once and see whether it can write working code specifically for the version installed in the project.

There are already examples of different types of memory working together. In [Mixture-of-Memories](https://arxiv.org/abs/2610.25425), one memory changes the network's internal state, while another influences word selection. The model adjusts their contribution for each token. New facts have a separate store that can be expanded after training.

## An example set of five banks

| Connected bank | Size | What it contributes to project work |
|---|---:|---|
| General knowledge | 500 GB | Language, concepts, and the relationships between them |
| Mathematics | 100 GB | Methods for calculation and checking results |
| Programming | 200 GB | Knowledge of languages and development techniques |
| Enterprise documentation | 20 GB | Library versions and internal rules |
| Personal bank | 5 GB | Decisions about my projects and preferences |
| **Total** | **825 GB** | |

This is a separate example for a system with multiple banks. The time it takes to work with it will depend on where each bank is stored and how often it is accessed.

For a set like this, I would like to choose where each part is stored myself. Rows that are accessed constantly could be kept on the graphics card, with the rest in RAM or on a storage drive. A publisher's bank could also reside on its server. In that case, I need to know in advance which queries leave my computer. Even a list of requested addresses can sometimes reveal which project I am working on. I would keep my personal bank locally.

## What exactly a bank publisher releases

Alongside the bank's name, I would like to see its version, a list of sources, an update date, and a list of compatible cores. The release would include validation tasks. For a library, for example, these would be small programs that must build and pass tests with the specified version.

```mermaid
flowchart TD
    subgraph cores["Выбираем вычислительное ядро"]
        direction LR
        home["Ядро для домашней видеокарты"]
        server["Ядро для сервера"]
        chip["Ядро специализированного процессора"]
    end
    home <--> access
    server <--> access
    chip <--> access
    access["Общие правила адресации и интерпретации строк"]
    access <--> science["Научные публикации"]
    access <--> docs["Документация конкретной версии"]
    access <--> personal["Личный банк"]
```

I propose checking compatibility at three levels.

1. **Reading.** The core correctly locates records and reconstructs from them the numbers the publisher stored.
2. **Computation.** It can use those numbers as data or weights for the required operation.
3. **Meaning.** Different cores using this bank give consistent answers, account for constraints, and correctly complete the validation tasks.

The core developer will be able to test a new version against banks that have already been released. The bank publisher will need to test an update on several cores. And I will be able to keep two documentation releases locally and select the right one for each project. The most interesting test is to connect two banks from different publishers to one core and give it a task that cannot be solved using either bank alone.

## An update on Tuesday

Suppose new documentation is released on Tuesday. The publisher has discovered an error in the description of time units. I install the correction. By evening, one of the programs stops passing its tests. How will I find out what happened?

First, I want to be able to repeat the task with the previous version of the bank, leaving everything else in place. If the result is restored, I have a short example I can send to the publisher. If the error occurs only in combination with my personal bank, the explanation will have to be sought in how the two sources work together.

That is why, along with the answer, I would like the option of obtaining a list of the versions involved and reproducing the computation. Accessing a record does not, by itself, prove that it changed the result. But I can repeat the work with a different version and test the hypothesis.

## Can a learned method of solving a problem be transferred to another network?

The publisher of a mathematics bank could teach the system to check dimensions and units of measurement in engineering formulas. After connecting this bank, I would like to find a place in my project where the program adds pressure in pascals to pressure in kilopascals without converting the units. A list of units is not enough. It needs to trace how the quantity changed across several functions and establish which units it had when it reached the addition operation.

This gives the bank another purpose. Along with information, we could distribute **learned methods of working with it**. One developer releases programs for dimensional checks, another prepares a bank of documentation for a library, and a third trains the system to select the appropriate check. My notation and the conventions adopted in the project remain in the personal bank.

For these parts to work together, agreeing on how many numbers fit in a row is not enough. The next program must understand where the original task sits in the working state, where the intermediate result is, which quantity it refers to, and where to return the answer. I would include handing unfinished work from one publisher's program to another's in compatibility testing.

## What can already be tested

In the [proposed experiment with DeepSeek tables](https://talgatiko.github.io/en/blog/lt-lm-deepseek-memory/), I plan to train the receiving network to read another network's records. Now I want to change the order of events. First, the customer installs a core. A year later, an independent developer releases a bank, and the customer can immediately test it on their own computer.

<a id="experiment-19"></a>

### Experiment 19. Can a method of solving a problem be transferred to another network?

One network will learn to check dimensions and reconcile units of measurement, then release a bank. Another will receive it after all its own weights and its reading module have been frozen. We will give it unfamiliar programs with errors in units of measurement. For comparison, we will connect a bank containing the same information about units but without the learned procedure. We will ask it to find the error and suggest a correction, then run the tests. This will let us check exactly what was transferred with the bank.

## Who will be able to publish banks?

There is a computational barrier to developing large language models. A team may know its subject extremely well, have an archive spanning many years, and know how to check solutions, yet lack the computational resources to train its own large model.

Imagine a small publisher of engineering reference books. It has something rare: editors who can show under which conditions a formula stops working. If preparing a specialized bank for several existing cores is enough, the publisher gains the ability to release and update this part of the neural network itself.

A university department could publish a bank of solution methods and validation tasks alongside a course. An equipment manufacturer could support each generation of its equipment separately. This could even increase the practical value of an old bank. A machine tool is still working fifteen years after its designers have moved on to the next series.

For an economy like this, I would calculate three quantities: how much the first release cost, how much it costs to support the next core, and how much it costs to correct a discovered error for all users. If the publisher has to repeat all the work every time the core is updated, the savings will quickly disappear. If running the validation tasks and releasing a small correction is enough, the same bank can remain in the hands of people who have spent years working in the subject.

## Who will teach a network to read another network's records?

I would set up an experiment with three networks. I would ask the first to read scientific publications and prepare a bank. I would give the second this bank and tasks the first network had never seen. The third would receive new publications, including some that refute earlier conclusions, and permission to add to the records. Then I would return the updated bank to the first two networks.

It would be especially interesting to see whether both networks can explain under which conditions the old conclusion remains valid and where the new one should now be used. To keep the experiment controlled, only the bank is passed between participants. The original papers, correspondence, and intermediate reasoning stay with the network that read them.

I would first test this on an artificially constructed history in which the dates and consequences of every change are known in advance. Here, it is easy to detect an error in which the latest rule is applied retroactively to old documents. I would then repeat the test on actual releases of a single library.

<a id="experiment-11"></a>

### Experiment 11. Do records retain their meaning after the core is replaced?

We select three compatible cores from different generations. The first creates a bank from documents, the second solves tasks, and the third updates some of the records. After each stage, we save a copy of the bank. Using the same tasks, we test all three cores with each copy, including versions created after the cores were trained.

We will put facts that have changed into one group of tasks, facts that remain valid into a second, and cases where the answer depends on the date or project into a third. We will add personal tasks whose correct results are known in advance. We will measure accuracy before and after replacing the core, the number of previously correct answers that become incorrect, and the time needed to restore compatibility. We will record separately whether this was possible without adjusting the reading module.

## Personal memory that will outlast several generations of neural networks

Suppose today we discovered that an old version of a library will continue running on one of the enterprise's servers for another year. I want to state this once. A month later, in another conversation, the network should account for this constraint on that server without extending it to all the others.

A new core will come out in a year, and I will replace my computer in three years. Suppose the new model has become much better at writing programs. Will I have to explain how my enterprise works all over again?

Even with text notes, there is a subtlety here. In a [study on transferring long-term memory](https://arxiv.org/abs/2610.05124), three model families were given the same 176 artificially constructed records. The authors tested whether stating conditions more explicitly would help preserve meaning when switching models. The experiment did not achieve a convincing improvement in the transfer of facts.

In my personal bank, I also want to preserve what the network has learned over years of working together. For example, from a brief remark, it can already find exactly the places I mean in a large project. How can I transfer this ability to a new computer?

Suppose the new core runs ten times faster than the old one. How much of my time will it take to teach it everything the old core and I can already do together? I can transfer the source code, documents, and all our correspondence. But to find the explanation of why we kept the old library in that correspondence, I will first have to remember that such an explanation once existed.

Before updating, I will give the old and new cores copies of my bank and several previous tasks without ready-made solutions. I need to know what the new network does better, what it has stopped finding, and whether the previous version can read its new records. While I am using two computers, the last point matters to me just as much as the first.

All three goals come together in this experiment. I want to install a faster core on a new computer, keep my banks, and connect fresh documentation prepared by other people. And immediately carry on working from where I stopped yesterday.

And ten years from now, I will open an old project and ask why we made that particular decision back then. By then, I will probably have gone through several computers and several generations of neural networks. I would like the answer to be found in a second.


## How small can artificial intelligence really be?

At the [beginning of this study](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/), I asked how small a neural network could be if it had access to all the knowledge it needed. Now I would propose giving it the same task with three different libraries.

The first contains the results of all censuses and the decisions of city councils. In the second, someone has already reconstructed each city's boundaries by year. The third also stores a learned method for recalculating the population. None contains a ready-made answer to my question.

How large a network would be needed in each of the three cases to correctly answer, in a second, how much the city's population has grown? And if tomorrow I ask about another city, how much of today's work will it have to repeat?

Perhaps there is no single answer to the question of the minimum complexity of a thinking mechanism. It also depends on how much of the work we have already done while preparing knowledge for use. This is the relationship I propose measuring in the [final experiment](https://talgatiko.github.io/en/blog/lt-lm-experiments/#experiment-21).

If it becomes possible to store methods for choosing subsequent actions in memory as well, we could arrive at a universal neural processor whose trained parameters all belong to connected banks. Processor developers could then improve computational devices, core developers could improve methods of reasoning, and bank publishers could improve knowledge and learned working techniques. And each of us would have something to transfer to the next computer.

In the introduction, I wrote that increasing the size of a library does not require increasing the size of the human brain.

Now I would like to find out how small a brain capable of using that entire library can be.

---

[Introduction](https://talgatiko.github.io/en/blog/how-small-can-ai-be-with-all-knowledge/) · [All articles](https://talgatiko.github.io/en/blog/lt-lm-series/) · [Experiments](https://talgatiko.github.io/en/blog/lt-lm-experiments/)
