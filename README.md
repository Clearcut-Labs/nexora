<!-- NEXORA · Clearcut Labs -->
<p align="center">
  <img src="assets/nexora-banner.svg" alt="NEXORA — Intelligence that builds itself" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Clearcut-Labs/nexora"><img src="https://img.shields.io/badge/PROJECT-NEXORA-8B7CFF?style=for-the-badge" alt="NEXORA"></a>
  <img src="https://img.shields.io/badge/STATUS-THEORY%20%26%20RESEARCH-17B8A6?style=for-the-badge" alt="Theory and research">
  <img src="https://img.shields.io/badge/EXECUTION-LOCAL--NATIVE-5C9DFF?style=for-the-badge" alt="Local native research direction">
  <a href="https://github.com/Clearcut-Labs"><img src="https://img.shields.io/badge/BUILT%20UNDER-CLEARCUT%20LABS-25243A?style=for-the-badge" alt="Clearcut Labs"></a>
</p>

<p align="center">
  <strong>A research theory for AI that develops reusable ways to reason.</strong><br>
  Not another claim that a new AI has already been built. A hypothesis to investigate, formalize, and test.
</p>

<p align="center">
  <a href="#start-here">Start here</a> ·
  <a href="HANDBOOK.md">Research handbook</a> ·
  <a href="THEORY/core-theory.md">Core theory</a> ·
  <a href="REFERENCES.md">References</a> ·
  <a href="ROADMAP.md">Roadmap</a>
</p>

---

## What is NEXORA?

NEXORA is an early-stage artificial intelligence research project maintained under **Clearcut Labs**. It explores a proposed approach called **Capability-Constructive Intelligence (CCI)**.

The basic idea is simple to explain:

Most AI systems learn patterns from large amounts of data and store what they learn in model parameters. NEXORA asks whether an AI system could also learn by **building reusable reasoning procedures**: small methods for solving a class of problems, checking whether those methods work, and combining successful methods to solve harder problems.

Think of the difference between memorizing the answer to one math problem and learning a method that helps solve hundreds of related problems. CCI investigates whether that second kind of learning can become a central part of an AI architecture.

This is a research direction, not a proven replacement for neural networks or language models. The ideas overlap with existing work in program synthesis, symbolic AI, inductive logic programming, meta-learning, continual learning, and formal verification. Establishing what is genuinely new will require careful comparison with that work.

## Start here

New to AI research? These are the best places to begin:

| If you want to understand… | Read |
| --- | --- |
| The idea without assuming an AI background | [The Research Handbook](HANDBOOK.md) |
| The proposed theory and equations | [Core Theory](THEORY/core-theory.md) |
| How a local system might be organized | [Local-Native Architecture](ARCHITECTURE/local-native-intelligence.md) |
| How the idea could be tested | [Validation Plan](RESEARCH/validation-plan.md) |
| The papers and research this builds on | [References and Reading Guide](REFERENCES.md) |
| What is planned next | [Roadmap](ROADMAP.md) |

## The central proposal

A CCI-style system would repeatedly perform six kinds of work:

1. **Understand** the task and identify what counts as a correct result.
2. **Choose** a reasoning strategy based on the task and available resources.
3. **Construct** a candidate procedure when existing capabilities are insufficient.
4. **Verify** the candidate using examples, held-out cases, counterexamples, and formal checks where possible.
5. **Compress** repeated structure into reusable abstractions without losing important behavior.
6. **Reuse and improve** validated capabilities on later tasks.

<p align="center">
  <img src="assets/cci-cycle.svg" alt="NEXORA capability construction and verification cycle" width="100%">
</p>

The important distinction is that a candidate procedure is not automatically trusted just because it produced one correct answer. It must demonstrate that it works beyond the example that inspired it.

## How could it work?

The proposal treats a reusable capability as a structured object rather than an unexamined answer. A capability might contain:

- Its purpose and the kinds of tasks it is meant to solve.
- Required inputs, expected outputs, and constraints.
- Preconditions and postconditions.
- A procedure, rule set, or composition of smaller capabilities.
- Dependencies on other capabilities.
- Tests, counterexamples, known limitations, and evidence.
- Version history and provenance: where it came from and why it was accepted.

The system maintains a library of these capabilities. When it receives a new task, it searches that library, selects a strategy, and decides whether to reuse, combine, adapt, or attempt to construct a new capability.

A simplified strategy-selection rule is:

`S^* = \\arg\\max_{S \\in \\mathcal{S}(T,C_t)} U(S \\mid T,C_t,B_t)`

Here, `T` is the task, `C_t` is the current system state, `B_t` is the resource budget, and `U` is a utility estimate balancing expected task performance, generalization, verification confidence, and cost. The utility must be calibrated against observed results; the system's own confidence is not proof.

A candidate capability should only be accepted when it meets a declared validation policy:

`A(c) = 1` only if the required correctness, held-out generalization, regression, resource, and safety checks pass.

Then the library update is:

`K_{t+1} = K_t \\cup \\{c : A(c)=1}`

This is a conceptual rule, not a completed algorithm. The exact representation, search method, validation thresholds, and learning procedure remain open research questions. More detail and additional equations are in [Core Theory](THEORY/core-theory.md).

## Why Prism AI is part of the story

**Prism AI is a flagship product of Clearcut Labs.** It also helped organize the NEXORA research effort: collecting and structuring ideas, organizing research notes and references, and helping turn scattered concepts into a documented research program.

Prism AI and NEXORA have different roles:

- **Prism AI** is a Clearcut Labs product and a research-organization workspace used during this project.
- **NEXORA** is the independent research theory being developed and evaluated here.

Prism AI is not being presented as the NEXORA reasoning engine, and its involvement does not validate CCI. The theory must stand or fall on its definitions, experiments, and reproducible evidence.

## Local-native direction

The local extension is called **CCI-L**. Its design goal is to keep core reasoning, learning, capability storage, verification, and updates on the user's own computer.

That goal raises practical questions that must be measured rather than assumed:

- Can the system run without cloud inference or remote training?
- What initial language, domain knowledge, and primitive operations does it need?
- How much disk storage and working memory does it require?
- How much CPU/GPU time and energy does learning consume?
- Can it improve on-device without silently sending private data elsewhere?

An installation footprint around **8 GB** is an engineering target discussed for the project, not a measured result or a guarantee of capability. Disk size, RAM, compute, latency, training time, energy use, and accuracy are separate measurements.

## What NEXORA is — and is not

<table>
  <tr><th>It is</th><th>It is not</th></tr>
  <tr><td>An early-stage theory and research program</td><td>A finished AI product or trained model</td></tr>
  <tr><td>A proposal for reusable, verifiable reasoning capabilities</td><td>A proven new form of intelligence</td></tr>
  <tr><td>A local-native research direction</td><td>A demonstrated 8 GB system</td></tr>
  <tr><td>A framework with testable hypotheses</td><td>Evidence that it beats ChatGPT or existing AI systems</td></tr>
</table>

We will label ideas as **proposed**, **implemented**, **tested**, or **reproduced**. No result should be claimed before the corresponding evidence exists.

## Research priorities

- Define a capability representation that can be inspected, composed, tested, and versioned.
- Identify the smallest useful domain in which capability construction can be demonstrated.
- Compare adaptive strategy selection with fixed strategies.
- Test whether capabilities transfer to held-out tasks and unseen combinations.
- Measure whether abstraction reduces storage without unacceptable accuracy or runtime costs.
- Test local persistence, learning, and regression control on real hardware.
- Map the proposal against prior work before making novelty claims.

A useful first demonstration would not be a general chatbot. It would be a constrained system that learns a reusable procedure from examples, verifies it on held-out cases, composes it with another procedure, and shows measurable transfer to a new task.

## Repository map

```text
nexora/
├── README.md
├── HANDBOOK.md
├── REFERENCES.md
├── ROADMAP.md
├── assets/
│   ├── nexora-banner.svg
│   └── cci-cycle.svg
├── THEORY/
│   └── core-theory.md
├── ARCHITECTURE/
│   └── local-native-intelligence.md
└── RESEARCH/
    └── validation-plan.md
```

## Research integrity

NEXORA is a theory under development. It should be improved by evidence, not protected from criticism. The project welcomes careful prior-art comparisons, counterexamples, alternative explanations, and experiments that could show the proposal is wrong.

The [Handbook](HANDBOOK.md) explains the idea in accessible language. The [References](REFERENCES.md) identify established work that informs the proposal. The [Validation Plan](RESEARCH/validation-plan.md) describes how claims should be tested.

## Project and attribution

**NEXORA is maintained under [Clearcut Labs](https://github.com/Clearcut-Labs).**  
Created and initiated by **[AJ30](https://github.com/akahn30)**.

**Flagship product:** [Prism AI](https://github.com/prismai-labs) — a Clearcut Labs product that helped organize the research materials and documentation behind this project.

<p align="center">
  <img src="assets/nexora-mark.svg" alt="NEXORA mark" width="88">
  <br><strong>NEXORA</strong><br>
  <sub>Intelligence that builds itself. A theory to be tested.</sub>
</p>
