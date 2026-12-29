<!-- NEXORA | Clearcut Labs -->
<p align="center">
  <img src="assets/nexora-banner.svg" alt="NEXORA — Intelligence that builds itself" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-THEORY%20%26%20RESEARCH-17B8A6?style=for-the-badge" alt="Theory and research">
  <img src="https://img.shields.io/badge/FOCUS-LOCAL--NATIVE-5C9DFF?style=for-the-badge" alt="Local native">
  <img src="https://img.shields.io/badge/ORGANIZATION-CLEARCUT%20LABS-25243A?style=for-the-badge" alt="Clearcut Labs">
</p>

<p align="center">
  <strong>A research theory for AI that develops reusable ways to reason.</strong><br>
  A hypothesis to investigate, formalize, and test. Not a claim that a new AI has already been built.
</p>

<p align="center">
  <a href="HANDBOOK.md">Beginner's handbook</a> ·
  <a href="THEORY/core-theory.md">Core theory</a> ·
  <a href="REFERENCES.md">Research references</a> ·
  <a href="ROADMAP.md">Roadmap</a>
</p>

---

## What is NEXORA?

NEXORA is an early-stage AI research project maintained under **Clearcut Labs**. It explores a proposed approach called **Capability-Constructive Intelligence (CCI)**.

Most AI systems learn patterns from data and encode what they learn in model parameters. NEXORA asks a different question: could an AI system also learn by **constructing reusable reasoning procedures**, checking whether those procedures work, and combining successful ones to solve harder problems?

Think of the difference between memorizing one answer and learning a method that works across many related problems. CCI investigates whether reusable, testable methods can become a central unit of learning in an AI architecture.

This idea overlaps with established research in program synthesis, symbolic AI, inductive logic programming, meta-learning, continual learning, and formal verification. Whether CCI offers a genuinely distinct contribution remains to be demonstrated.

## The idea at a glance

A CCI-style system would:

1. **Understand** the task and define what a correct result means.
2. **Select** a strategy based on the task and available resources.
3. **Construct** a candidate procedure when existing methods are insufficient.
4. **Verify** it using held-out examples, counterexamples, and formal checks where possible.
5. **Compress** repeated structure into reusable abstractions.
6. **Reuse and improve** validated capabilities on later tasks.

<p align="center">
  <img src="assets/cci-cycle.svg" alt="NEXORA capability construction and verification cycle" width="100%">
</p>

A candidate procedure is not trusted just because it solved one example. It must be tested beyond the example that inspired it.

## How could it work?

The proposal treats a reusable capability as a structured object, not just a saved answer. It could include its purpose, input and output requirements, preconditions, procedure, dependencies, scope, tests, known limitations, provenance, and version history.

The system maintains a library of these capabilities. For a new task, it searches the library and decides whether to reuse, combine, adapt, or attempt to construct a new capability.

A simplified strategy-selection rule is:

`S^* = \\arg\\max_{S \\in \\mathcal{S}(T,C_t)} U(S \\mid T,C_t,B_t)`

Here, `T` is the task, `C_t` is the current system state, `B_t` is the resource budget, and `U` estimates task performance, generalization, reuse value, verification confidence, and cost. These estimates must be calibrated against observed results. A system's own confidence is not proof.

A candidate capability is accepted only when its declared validation policy passes:

`A(c)=1` only if required correctness, held-out generalization, regression, resource, and safety checks pass.

Then:

`K_{t+1}=K_t \\cup \\{c:A(c)=1}`

These are proposed mathematical abstractions, not a completed algorithm. The exact capability representation, search procedure, and acceptance thresholds remain open research questions. The [Core Theory](THEORY/core-theory.md) develops the model and its equations in more detail.

## Start here

| What you want to understand | Document |
| --- | --- |
| The idea, explained for people new to AI | [Research Handbook](HANDBOOK.md) |
| The formal proposal and equations | [Core Theory](THEORY/core-theory.md) |
| How a local system might be designed | [Local-Native Architecture](ARCHITECTURE/local-native-intelligence.md) |
| How the theory could be tested | [Validation Plan](RESEARCH/validation-plan.md) |
| The established research this builds on | [References and Reading Guide](REFERENCES.md) |
| What is planned next | [Roadmap](ROADMAP.md) |

## Why Prism AI is part of the story

**Prism AI is a flagship product of Clearcut Labs.** It also helped organize the NEXORA research effort by helping structure ideas, research notes, references, and documentation into a coherent project.

The roles are distinct:
- **Prism AI** is a Clearcut Labs product and research-organization workspace used during this project.
- **NEXORA** is the independent research theory being developed and evaluated here.

Prism AI is not being presented as the NEXORA reasoning engine, and its involvement does not validate CCI. The theory must stand on its definitions, experiments, and reproducible evidence.

Explore the [Prism AI project](https://github.com/prismai-labs/Prism-Ai).

## Local-native direction

The local extension is called **CCI-L**. Its design goal is to keep core reasoning, learning, capability storage, verification, and updates on the user's own computer, without requiring cloud inference or remote training.

A local system still needs an initial foundation: primitive operations, a representation language, data, and some source of language or domain knowledge. It cannot learn everything from nothing.

An installation footprint around **8 GB** is an engineering target to investigate, not a measured result. Disk size, persistent data, peak RAM, compute, latency, training time, energy use, and accuracy must be measured separately.

## What NEXORA is — and is not

| It is | It is not |
| --- | --- |
| An early-stage theory and research program | A finished AI product or trained model |
| A proposal for reusable, verifiable reasoning capabilities | A proven new form of intelligence |
| A local-native research direction | A demonstrated 8 GB system |
| A framework with testable hypotheses | Evidence that it beats ChatGPT or existing systems |

The project labels work as **proposed**, **implemented**, **tested**, or **reproduced**. No result should be claimed before the evidence exists.

## Research priorities

- Define a capability representation that can be inspected, composed, tested, and versioned.
- Choose a narrow domain where capability construction can be demonstrated.
- Compare adaptive strategy selection with fixed strategies.
- Test transfer to held-out tasks and unseen combinations.
- Measure whether abstraction reduces storage without unacceptable accuracy or runtime costs.
- Test local persistence, learning, and regression control on real hardware.
- Compare the proposal with prior work before making novelty claims.

A useful first demonstration would be a constrained system that learns a reusable procedure from examples, verifies it on held-out cases, composes it with another procedure, and measures transfer to a new task.

## Repository map

```text
nexora/
├── README.md
├── HANDBOOK.md
├── REFERENCES.md
├── ROADMAP.md
├── assets/
│   ├── nexora-banner.svg
│   ├── nexora-mark.svg
│   └── cci-cycle.svg
├── THEORY/
│   └── core-theory.md
├── ARCHITECTURE/
│   └── local-native-intelligence.md
└── RESEARCH/
    └── validation-plan.md
```

## Research integrity

NEXORA is a theory under development. It should be improved by evidence, not protected from criticism. We welcome prior-art comparisons, counterexamples, alternative explanations, and experiments that could show the proposal is wrong.

## Project and attribution

**Maintained under [Clearcut Labs](https://github.com/Clearcut-Labs).**  
**Created and initiated by [Aiden Khan (AJ30 / @akahn30)](https://github.com/akahn30).**  
**Flagship product:** [Prism AI](https://github.com/prismai-labs/Prism-Ai), which helped organize the research materials and documentation behind this project.

<p align="center">
  <img src="assets/nexora-mark.svg" alt="NEXORA mark" width="76"><br>
  <strong>NEXORA</strong><br>
  <sub>Intelligence that builds itself. A theory to be tested.</sub>
</p>
