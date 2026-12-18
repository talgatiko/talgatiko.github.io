---
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/it/open-modular-neural-network.md
description: "An open modular neural network: a shared foundation, independent
  experts, and collaborative development."
date: 2026-10-22
author: Талгат Зайниев
title: A Neural Network We Can Develop Together
published_date: 2026-10-29
source_sha256: fe57b1e2171df29ff3c7747316cd311ae9f7eae4efe29f3884f2858984f42e16
approval_sha256: fe57b1e2171df29ff3c7747316cd311ae9f7eae4efe29f3884f2858984f42e16
translation_source_sha256: fe57b1e2171df29ff3c7747316cd311ae9f7eae4efe29f3884f2858984f42e16
translation_input_sha256: e5981e7db5b65ac74252e5f20f0ddb66bfdb5bfe2993322ed8bc8a3c1066b868
translation_engine: Codex
translation_model: gpt-6-astra
---
# A Neural Network We Can Develop Together

Imagine an open neural network on your home computer rivaling large closed models in quality. Its capabilities grow thanks to contributors who develop individual specializations and use one another’s results.

That is the goal of an open modular neural network: to bring together the work of independent contributors, each improving their own area. A relatively small organization could start this project by releasing a useful shared foundation and enabling others to add compatible specializations. As these develop, the capabilities of the entire system would grow.

Its library could include a generalist programmer, Python and Go specialists, a system administrator, a mathematician, an editor, and an artist. Users install the experts they need, and the system itself determines when to use each one. A general-purpose component handles general conversation and tasks for which there is no suitable specialist.

For example, you ask it to build a small service. The generalist programmer helps analyze the task, the Python expert writes the program, and the system administrator joins in when it is time to configure the server. Another project might need a mathematician and a Go specialist. The system chooses the appropriate experts itself, and after switching, they continue the shared work, preserving requirements and intermediate results.

For users, this is an opportunity to assemble a system suited to their activities. For expert developers, it is a chance to focus on what they know best. A research group can work on its own discipline, a programming team on a language or a class of tasks, and a publishing house on working with text. Contributors do not need to build an entire general-purpose model to make a useful contribution.

## A Shared Foundation, Different Contributors

Such a project could be called a people’s neural network. You can participate as either a user or a developer of an individual specialization. Both aspects of accessibility matter: the ability to run the system with relatively modest resources and the ability to develop it piece by piece.

Linux provides a reference point for the scale of adoption. Its kernel underpins [Android](https://developer.android.com/guide/platform/index.html), which Google reported in May 2025 had [more than three billion active devices](https://blog.google/products-and-platforms/platforms/android/the-android-show-io-2025/). The Linux family is also used on [supercomputers in the TOP500 list](https://www.top500.org/statistics/details/osfam/1/). A shared open foundation can serve both the owner of a mass-market device and an organization with enormous computing resources.

A modular neural network needs the same reach: a home computer, a workstation, an enterprise server, or a large computing facility. Contributors choose hardware and modules to suit their tasks while retaining the ability to develop the shared foundation.

The first release must be useful even before a large community emerges. The initiating organization prepares a general-purpose component, an automatic router, multimodal capabilities, and 5–10 domain experts. Here, a domain means a field of knowledge or a set of tasks: programming in general, working with a particular language, administration, or text editing. The system is released together with the tools and rules that will enable others to train their own modules.

Contributors then develop individual specializations. One team releases an improved Python expert, another a Go expert, and a third improves the system administrator. Users update the modules they need. The library may grow to hundreds or thousands of experts, while an individual computer retains only a selected set.

As with Linux, the shared foundation could also attract large companies. A company supports the components it uses itself; other contributors focus their efforts on their own specializations. The shared parts, meanwhile, need ongoing maintenance and funding.

## Why This Will Run Fast on a Home Computer

During operation, the general-purpose components and one selected expert reside in fast memory. The other installed modules wait in the computer’s RAM; a broader library can be kept on a storage device. Users do not need to load everything the community has created into GPU memory.

The selected specialist works on a portion of a response, several messages, or an entire conversation. When the task changes, the system brings in another. Once loaded, an expert stays in GPU memory for a long time, so its weights do not have to be constantly transferred between storage and compute units. This sharply reduces the volume of transfers and makes such a system substantially faster than a giant dense model that has to keep loading weights from RAM.

For the first implementation, the proposed budget is 16 GB of GPU memory for the entire active set: general-purpose components, the router, one expert, the cache, and working data. For a home computer with an RTX 5070 Ti, the estimated target is **40–80 tokens per second**, or about 13–25 seconds to generate 1 000 tokens after processing the prompt and loading the required expert. The assumptions behind this estimate are given in the technical section.

A domain expert may contain billions of parameters and be comparable in size to the general-purpose component. Over time, the entire library could contain trillions of parameters, while only the required specialization participates in the current work.

This architecture combines a large collection of specializations with a small active set. Independent teams improve the data and training for their experts, and users gain access to their capabilities on affordable hardware.

## How to Make Contributions Work Together

Contributors will need more than training instructions. They need published compatibility rules, supported versions of the shared foundation, a description of each expert’s capabilities, and a way to evaluate its quality. A label such as “mathematician” or “programmer” should come with information about the author, intended purpose, and evaluation results.

The process for adding new modules is especially important. The router must be able to learn to recognize tasks in which a new expert is useful. Integration under published rules will allow contributors to expand the library without the central team having to make bespoke changes to the entire system.

Updates to the shared foundation must also take into account the work already invested in specializations. Without stable compatibility rules, contributors risk losing the results of their work when versions change. Maintaining the platform is therefore as much a part of the concept as training models.

Collaboration between several independent teams could provide an initial test of the idea. Each trains its own expert according to the published rules. Another organization then assembles a useful set from these modules: the system automatically uses the new capabilities and continues to work after updates.

Such collaboration will lay the foundation for expanding the project. A relatively small organization can start it, and further development will become a shared endeavor. Each contributor improves their own area while benefiting from the results of others. It is from this joint work that an open system capable of rivaling large corporate models will grow.

## Technical Design and Target Parameters

The general-purpose part can be organized in two ways:

1. A small dense model serves as a permanent core. Experts connect to it and specialize the computation.
2. An automatic router directs the task to one of the available models. These include a zeroth expert trained on the project’s entire corpus: a general-purpose model for cases where there is no better specialist. A small shared core may precede these models.

In both variants, the absence of a required module does not stop the work: the general-purpose core or the zeroth expert handles the request.

An expert may contain billions of parameters; the proposal is not limited to small LoRA adapters—a parameter-efficient fine-tuning method. What matters is the ability to develop experts separately, their compatibility with the overall system, and their ability to perform a particular set of tasks.

For the first implementation, the proposal is to choose a target inference platform—inference being the execution of an already trained system—with **16 GB of GPU memory in total for the core, the router, one active expert, and the cache**. The other installed experts reside in the computer’s system RAM and are transferred to GPU memory when needed. Model sizes and the execution configuration are chosen to fit this budget.

| Element | Purpose and placement |
|---|---|
| Shared core | The general-purpose foundation in the first variant; a possible small shared component in the second. Included in the GPU memory budget |
| Router | Classifies the available stream, selects the expert, and determines when to switch. Resides in GPU memory |
| Active expert | One selected domain module; may contain billions of parameters. Resides in GPU memory |
| Cache and working buffers | Context state, including the KV cache—stored attention keys and values, if the chosen architecture uses one—and intermediate computation data. Included in the same 16 GB |
| Other experts | Stored in RAM; the amount of memory required depends on the composition of the library |
| Multimodal components | Process images, audio, and other supported inputs. Their placement needs to be determined, and their GPU memory use must also be included in the overall budget |

Logical execution diagram:

```mermaid
flowchart TD
    Input[Input data] --> Media[Text and multimedia preparation]
    Media --> Router[Automatic router]
    Router -->|Selection and switching| Compute[Core and one selected expert]
    RAM[RAM: other experts] -->|Loading the selected module| Compute
    Compute --> Output[Response continuation]
    Output -.->|New tokens| Router
    Compute <--> Cache[Cache and working state]
    subgraph GPU[GPU memory: total budget of 16 GB]
        Router
        Compute
        Cache
    end
```

The diagram shows placement and control; the exact neural network connections depend on the architectural variant. In the variant with a zeroth expert, it takes the place of the selected model when there is no better specialist. The design does not assume that both the zeroth expert and a specialized expert are kept in GPU memory at the same time. If a permanent general-purpose core is used, it provides standalone operation when a specialized module is absent.

The budget includes all weights, caches, and auxiliary data placed on the GPU. Model sizes are chosen with the weight storage format, context length, multimodality, and execution overhead in mind. The 16 GB budget applies to inference; training requirements are determined separately.

The system can start with **5–10 experts**. For example: a generalist programmer, Python and Go specialists, a system administrator, a mathematician, an editor, an artist, and a specialist in talking to idiots. In the variant with a zeroth expert, that expert must also be included in the initial set. The list illustrates the selection principle: a domain can be defined by either a field of knowledge or a type of activity.

The system preparation sequence:

1. Train the general-purpose core or zeroth expert on the entire selected corpus.
2. Prepare an initial classification of the data and train an automatic classifier.
3. Apply the classifier to the corpus and direct the material to the training of the corresponding domain experts.
4. Train the experts and prepare the system to continue working with a mixed history after switching.
5. Use the same classifier as the router during inference.

During generation, the router receives the entire available stream but retains the current expert as long as it suits the task. It may suggest several candidates in order of preference. The selected available module is loaded. Switching is possible within a single response; how long each expert works is determined by how the task develops.

After a switch, the textual history and necessary work results are preserved. The chosen architecture and training must ensure compatibility of internal states and preparation of the cache for the new expert.

For example, the router may determine that expert A is best for the current segment, B is suitable if A is unavailable, and C is the fallback. If no suitable module is available, the general-purpose component continues the work. The same rule applies when user-created experts appear: the system gains the ability to recognize tasks in which a new module is useful through an update to the classifier or its connection to the library.

### Speed Estimate on the RTX 5070 Ti

For a 16 GB configuration, the **GeForce RTX 5070 Ti** is suitable. The standard RTX 5070 has 12 GB of GPU memory. [NVIDIA specifications](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5070-family/).

A published llama.cpp benchmark provides a practical reference: the RTX 5070 Ti generates **176.85 tokens/s** on Llama 2 7B with four-bit Q4_0 weights residing entirely on the GPU. This is the result of a 128-token generation benchmark using CUDA and without Flash Attention. [llama.cpp results table](https://github.com/ggml-org/llama.cpp/discussions/15013).

For the proposed system, let us take a larger active set: 8–12 GB of four-bit weights for the general-purpose components and one expert. The remaining GPU memory is allocated to the cache and working data. The assumed operating conditions are a single text request, a context of up to 4096 tokens, and an expert that has already been loaded. With an effective weight-reading bandwidth of 480–640 GB/s, we get:

| Active weights | Estimated generation speed |
|---|---|
| 8 GB | 60–80 tokens/s |
| 10 GB | 48–64 tokens/s |
| 12 GB | 40–53 tokens/s |

The estimate is obtained by dividing the effective weight-reading bandwidth by the size of the active weights. The range of 480–640 GB/s is a calculation assumption with a margin relative to the cited benchmark. Thus, the target for this configuration is **40–80 tokens/s**, or about **13–25 seconds per 1 000 tokens**. This is the text generation time after prompt processing and expert loading; those two operations are accounted for separately.

### How This Differs from Frequent Expert Routing

The starting point was Mixture of Experts, or MoE, architectures. In a typical sparse MoE, selection is performed for individual tokens in the expert layers. Even choosing only one expert per layer does not eliminate the possibility of frequent changes in the weights used during generation. Some architectures, such as Switch Transformer, also balance expert usage during training. This balances the training load; it is not a requirement to use every expert in every conversation. [Switch Transformer](https://arxiv.org/html/2101.03961v3).

In the proposed system, a complete domain specialization works over an extended stretch. A mathematician and a programmer may take turns when developing a program for a physics experiment. The other domains remain outside the active set. The advantage comes from how long an expert works and how infrequently other modules need to be loaded.

Once loaded, a large expert remains in use in GPU memory for a long time. The rest of the library does not participate in every subsequent computation and does not require constant transfers to the GPU. When experts are switched, space is freed for the new module.

Compared with running a giant dense model that does not fit into GPU memory on the same hardware, this arrangement sharply reduces the volume of weights that must be moved regularly. Even if all the experts together occupy more space than that model, the current continuation requires only an active set that is small relative to the library. The library can therefore be enormous while generation remains fast: at each step, only the loaded specialization is at work.

To add a new specialization, contributors must receive training tools, compatibility rules for the core and multimodal components, an expert description format, and a procedure for inclusion in automatic selection. The library can grow independently of the size of the active set, as long as the required module can be loaded and the task performed within the specified budget.

### Technical Predecessors

The proposal has technical predecessors. [DEMix](https://aclanthology.org/2022.naacl-main.407/) investigates explicit domain experts and expansion of their set. [MoCLE](https://arxiv.org/html/2312.12379v2) uses prior clustering of instructions for expert routing. [MeteoRA](https://arxiv.org/html/2405.13053v3) examines automatic selection of ready-made adapters during inference. These works help explain which mechanisms are already available. The proposed organizational task is to bring the training, integration, and automatic use of independently developed large modules together into a sustainable shared platform.
