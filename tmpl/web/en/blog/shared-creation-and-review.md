---
author: Талгат Зайниев
description: A proposal for a shared open tool for creating work, checking
  requirements, and making acceptance rules transparent.
title: "A Shared Tool for Creating and Reviewing Work: A Proposal for Open
  Acceptance Rules"
date: 2026-10-31
source: https://github.com/talgatiko/talgatiko.github.io/blob/main/tmpl/web/ru/blog/shared-creation-and-review.md
source_sha256: 3bbbe5eec5b36e187d3da0ac345ebff7563f2e187fb00d1d9775cac76cc80c40
approval_sha256: 3bbbe5eec5b36e187d3da0ac345ebff7563f2e187fb00d1d9775cac76cc80c40
translation_source_sha256: 3bbbe5eec5b36e187d3da0ac345ebff7563f2e187fb00d1d9775cac76cc80c40
translation_input_sha256: 0ff11dadc80474633fbc932d8af8f560a4448eed2ad19c8dcf0e9baeeafba8f5
translation_engine: Codex
translation_model: gpt-6-astra
---
# A Shared Tool for Creating and Reviewing Work: A Proposal for Open Acceptance Rules

**This is a conceptual proposal for changing the process by which work is accepted.** It describes the idea of a shared open tool for authors and reviewers, with development organized by the process owner. The effectiveness of the proposed approach remains to be tested in practice.

**A research paper — a journal.** A paper arrives at a journal's editorial office. The author has used AI to prepare the text more quickly, write code for calculations, and present the results. Now the editor and peer reviewer must determine what lies behind it. Are the data available? Does repeating the calculation yield the reported results? Do the conclusions reflect the work carried out? Faster preparation of a paper does not, by itself, reduce this review effort. As the flow of manuscripts grows, reviewers' time becomes a constraint on the entire process.

The journal has requirements, but the author may learn about some of them only through review comments. Correspondence follows: the method description is missing, the calculations cannot be repeated, additional information is needed. Much of this work could have been done before submission if the author had known the requirements in advance and had a tool for meeting them.

**A code change — a software project.** A pull request arrives in a project. AI has helped the developer quickly implement a feature, write tests, and prepare a description. The project maintainer must establish exactly what has changed, which cases have been tested, and whether the new feature breaks existing behavior. When acceptance rules are incomplete, the familiar exchange of comments begins. The author reworks the contribution; the reviewer reads it again. Together, they gradually discover requirements that could have been known from the outset.

**Student work — acceptance and assessment.** A student submits an assignment. With AI, the student can quickly prepare a coherent text, solve a problem, or put together a program. The teacher must determine whether the assignment has been completed and what the student actually understands. If the criteria amount to formatting, length, and a familiar answer structure, a polished piece of work passes review regardless of whether the learning objective has been achieved. If substantive requirements exist only in the teacher's head, a conscientious student also has to guess them.

The same underlying structure recurs in all three cases:

- **The author** creates and submits the work.
- **The work** is a paper, code change, or student assignment submitted for acceptance.
- **The reviewer** decides whether the work is accepted.
- **The process owner** is responsible for the overall outcome and has the authority to set rules for both sides.

There are many authors, the procedure repeats, and the ability to produce new work quickly increases the potential volume of submissions. Meanwhile, the cost of confirming their suitability remains with the receiving side. There is no end to arguments about who should spend more time. **Changing the process itself requires the involvement of its owner.**

The owner cares about both the quality of accepted work and the cost of preparing and reviewing it. Rejection is not a success in itself, any more than a full queue of submissions is. The owner needs suitable work to pass, unsuitable work to be filtered out, and participants to avoid wasting effort on preventable obstacles.

**The proposed approach begins with a decision by the owner.** The owner requires the reviewer to formulate open acceptance requirements and organizes joint work by reviewers and authors on a tool that helps meet those requirements.

The openly available list must explain:

- **What is required** of the work.
- **Why it is required** — the purpose the requirement serves.
- **How compliance is checked** — the materials and actions needed for verification.

A reproducibility requirement, for example, must specify what materials the author provides and what the receiving side must be able to repeat. A requirement for student work must be linked to a verifiable learning outcome. Where expert judgment is needed, the subject of that judgment should be stated explicitly. Promising a fully automated check of an undefined requirement is pointless.

**The next step is the joint development of an open skill or agent.** Here, a skill means a set of instructions, templates, and software checks that AI can use when preparing work. The particular form it takes is secondary. What matters is that authors and reviewers develop it together, can read its code and instructions, see its change history, and propose corrections.

The reviewer brings experience of errors, ways of detecting them, and an understanding of the purpose of acceptance. Authors show where requirements are ambiguous, which information is difficult to obtain, and which actions have to be repeated pointlessly. When both sides try to build a working tool, it is not enough to write “format appropriately” or “provide sufficient justification.” They have to agree on what those words mean.

**Creating the skill together changes the relationship.** The author and reviewer now have a shared undertaking with a verifiable outcome: work done in good faith can be prepared and submitted in an established way. A disagreement becomes a reason to clarify a rule or fix the tool. A requirement that yesterday surfaced in an unexpected rejection today becomes part of a procedure available to everyone.

The skill has **three connected functions**:

1. **Helping create work that meets the requirements as it is being produced.** The skill takes them into account from the outset: when choosing the structure, methods, necessary data, and ways of substantiating the result. It helps the author obtain a result and ensure compliance within a single process.
2. **Preliminary checking** of conditions that can be checked before submission.
3. **Preparing supporting materials** for the reviewer.

The supporting materials include the versions of the requirements and the tool, the results of the checks performed, necessary information about how the work was carried out, explanations of decisions, and answers to anticipated questions. The author sees any problems detected in advance and can resolve them before submission.

Logging must have a clear purpose. The reviewer needs information that makes it possible to understand the origins of the result and repeat a substantive check. A meaningless log thousands of lines long merely shifts the old burden into a new document. The usefulness of each requested record depends on which question it helps resolve.

In research, **the openness of the skill is essential**. Its outputs should be:

- **The paper itself**, presenting the research and its conclusions.
- **A verifiable Jupyter notebook in a standardized format**, connecting the source data or the conditions for accessing them, processing methods, code, calculations, tables, and charts.

The reader must be able to understand how the reported results were obtained. Execution requirements and limitations on reproducibility are also part of the package. For research that cannot be verified by computation alone, the evidence and procedures needed beyond the notebook are specified separately.

In a software project, an equivalent package includes the code change, tests of the agreed cases, and an explanation of the behavior affected. In student work, it must reflect the purpose of the assignment: for example, showing the steps of a solution and preparing material for discussion with the teacher. The curriculum itself determines what AI assistance is permitted. If the student's own understanding needs to be established, an appropriate check remains part of the procedure — discussing the solution, explaining an error, or completing a modified assignment.

**The skill accumulates experience:**

- a recurring question from the reviewer becomes an explanation prepared in advance;
- an identified class of errors becomes a new check;
- an unclear requirement becomes a clarified rule and an example.

Authors and reviewers discuss changes openly; the process owner is responsible for the procedure for adopting them. The applicable version of the requirements must be known at submission, so that an update does not become yet another way to change acceptance conditions unexpectedly.

This approach has an important consequence:

> **Helping the author makes it possible to make review more rigorous.**

If the system provides an accessible way to prepare data, repeat a calculation, and explain a result, it has grounds to require this of everyone. The skill makes stricter requirements practically achievable for a conscientious author. Effort invested once in the tool benefits many participants. More thorough checking becomes part of the normal preparation of work, and its cost no longer falls entirely on each new author and each new reviewer every time.

The receiving side must, of course, confirm the submitted check results. A green check mark on the author's computer does not yet mean that the reviewer has received the same materials and obtained the same result. Repeatable checks can be run automatically on receipt. In research, successfully running a notebook confirms that particular computations have been performed; the reliability of the source data and the validity of the conclusions may require other evidence.

This brings us to the main organizational question: **what additional value does the reviewer's work provide?**

Consider an arrangement in which requirements are incomplete, vary from case to case, or are known only to the reviewer. The reviewer issues comments, returns work, accepts some submissions, and rejects others. Visible activity develops around this role. The author spends time making corrections, the manager sees a busy employee, and rejection looks like evidence of rigor. In such an arrangement, someone can spend years doing the intellectually undemanding work of checking against their own expectations and present it as substantive review.

The distribution of accepted and rejected work, on its own, says nothing about the system's ability to detect deception. A large number of rejections may indicate high-quality scrutiny, unclear requirements, or arbitrary decisions. A conscientious author may get stuck on an undisclosed condition, while a deliberately fabricated submission may satisfy the reviewer's familiar expectations. To judge the usefulness of review, we need to know what it detects and what it misses.

The work of researcher Sholto David is instructive: he examines already published papers and publicly points out signs of image manipulation. For example, in his [analysis of papers by Dana-Farber researchers, published on 2 January 2024](https://forbetterscience.com/2024/01/02/dana-farberications-at-harvard-university/), he compares images and notes suspicious duplications and splicing, including instances discussed by other PubPeer participants.

In a separate case, on 31 July 2024, Frontiers in Molecular Biosciences retracted a paper on the immunological characterization of lung adenocarcinomas that had been published in January 2021. The publisher reported images appearing in papers by unrelated groups, deemed the data and conclusions unreliable, and thanked David for raising the issue. This is recorded in the [official retraction notice](https://www.frontiersin.org/journals/molecular-biosciences/articles/10.3389/fmolb.2024.1469693/full). The [original paper's page](https://www.frontiersin.org/journals/molecular-biosciences/articles/10.3389/fmolb.2020.603701/full) lists the editor and two reviewers.

**The work had already passed peer review and been published — yet substantial problems with its reliability emerged later.** Such a case shows the limits of the review that took place and raises the question of what, exactly, it ensured. At the same time, the problems identified and the retraction do not amount to established malicious intent on the authors' part: that conclusion requires a separate investigation.

A shared open skill makes this substitution of checking expectations for substantive review more visible. If work has been prepared according to agreed rules and the receiving side has confirmed that it passed the formal checks, **manually checking the same points again requires a separate justification**. An unexpected comment must also be given a clear status:

- a known requirement has been violated;
- an error in the shared tool has been found;
- a new condition has been proposed.

All three situations can be discussed and resolved. An unspecified “this doesn't work for me” is no longer a sufficient explanation.

This is where **the need for pressure from the process owner** becomes clear. The reviewer may be an excellent specialist who actively wants such an arrangement. But a stable system must not depend on that person's willingness to make their own work transparent and possibly reduce its volume. It is difficult for a participant to voluntarily give up a position that allows them to determine acceptance conditions and the measure of their own usefulness single-handedly. The author, meanwhile, usually lacks the authority to change the reviewer's position.

In the proposed arrangement, the owner therefore makes cooperation mandatory, allocates time to developing the shared tool, and resolves disputes about requirements. The owner also faces a harder decision: acknowledging that some work may disappear after automation. One cannot simultaneously promise to reduce repetitive labor and guarantee in advance that every existing manual operation will be retained.

There are then **two possible outcomes**:

1. **A separate manual review becomes redundant.** If the conditions being checked fully determine acceptance and are reliably verified by the shared tool, the owner can remove it. Eliminating this work would be a result of improving the process.
2. **The reviewer is given a specific task: detecting fabrication and circumvention of the rules.** The reviewer establishes where the claimed compliance diverges from reality: whether the data are authentic, whether the evidence relates to this particular work, and whether the demonstration has been deliberately arranged to conceal a violation.

Acceptance criteria remain open; specific test cases for detecting circumvention may be selected independently. A hidden check of a known requirement must not turn into a hidden new requirement.

For research and student work, another distinction must be preserved: a substantive error can occur without malicious intent. If an acceptance decision requires expert judgment, the owner must identify and justify this remaining function. Assessing the scientific validity of a conclusion or a student's own understanding does not become unnecessary simply because a notebook exists. The principle is the same: every kind of human review must have its own subject and an outcome that can be explained.

**This also makes the owner accountable.** The owner will have to assess:

- the combined time spent by author and reviewer;
- the number of repeated returns for revision;
- erroneous rejections;
- violations discovered after acceptance.

The owner will also have to test the system's ability to find known defects and ways of circumventing the rules. Neither a reduction in time nor an increase in rejections, taken separately, proves improvement. If the new approach has merely added another mandatory report for everyone, the owner has failed to do the job.

The right to decide which work moves forward must come with a duty to explain the grounds for that decision. The author presents the work and evidence of its compliance. The reviewer presents the substance and outcome of the additional review. The owner is responsible for ensuring that this shared procedure delivers benefits proportionate to the effort spent.
