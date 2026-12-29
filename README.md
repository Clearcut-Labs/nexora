# NEXORA
### Capability-Constructive Intelligence, Local-Native (CCI-L)

**Intelligence that builds itself.**

NEXORA is a research project exploring a local-native approach to artificial intelligence. Its central hypothesis is that a system may develop increasingly general problem-solving abilities by constructing, verifying, organizing, and reusing compact reasoning capabilities.

The long-term ambition is an AI system whose training, learning, reasoning, memory, and architectural improvement happen on the user's own computer, without requiring cloud inference or remote training.

> **Research status:** Proposed theory and architecture. Not yet experimentally validated.

## Research vision

NEXORA investigates whether intelligence can be developed through reusable capabilities rather than relying primarily on the accumulation of model parameters.

A capability is a verified, reusable operation or structured procedure with defined inputs, outputs, preconditions, postconditions, dependencies, and known limitations.

The system is intended to:
1. Interpret an objective and its constraints.
2. Select a suitable reasoning strategy.
3. Compose existing capabilities to attempt a solution.
4. Identify gaps when existing capabilities are insufficient.
5. Construct candidate capabilities.
6. Verify candidates against examples, counterexamples, and regression tests.
7. Compress repeated structures into reusable abstractions.
8. Improve its learning and reasoning architecture through controlled, reversible updates.

## Local-native by design

NEXORA's target architecture is local-first at every stage:

- Local foundational training and initialization.
- Local inference and reasoning.
- Local experience-based learning.
- Local capability construction and verification.
- Local persistent knowledge and memory.
- Local evaluation and architectural updates.

No cloud service should be required for core operation. Optional network access, if implemented, must be explicit and must not silently transmit private learning data.

A local foundation is still necessary: language and world knowledge cannot appear from nothing. The research must specify what initial data, primitives, and training process are installed locally, and how subsequent learning proceeds on-device.

## Resource-efficiency objective

An initial **8 GB installation-footprint target** is a design constraint to investigate, not a demonstrated requirement or performance result. Installation storage, runtime RAM, compute requirements, and training time are separate metrics and must be reported separately.

NEXORA does not claim that an 8 GB system can currently outperform ChatGPT. The project aims to test whether a compact architecture can outperform selected larger systems on clearly defined tasks and eventually broaden those comparisons.

## Proposed architecture

| Subsystem | Responsibility |
|---|---|
| Objective interpreter | Converts input into structured goals and constraints |
| Strategy selector | Chooses reasoning approaches based on task and resource limits |
| Capability engine | Composes existing operations and proposes new capabilities |
| Verification engine | Checks correctness, counterexamples, and regressions |
| Compression engine | Finds reusable structure and reduces duplication |
| Learning engine | Updates capabilities from locally available experience |
| Architecture manager | Tests, versions, accepts, or rolls back system improvements |
| Local knowledge store | Persists capabilities, dependencies, evidence, and provenance |

## Core research hypotheses

- **H1 — Capability reuse:** A capability learned from one task improves performance on unseen related tasks.
- **H2 — Adaptive strategy:** Task-dependent strategy selection outperforms fixed-strategy baselines.
- **H3 — Safe structural improvement:** Verified updates improve performance without unacceptable regression.
- **H4 — Compression:** Capability-based representations reduce persistent storage at comparable task performance.
- **H5 — Compositional generalization:** Existing capabilities can be combined to solve unfamiliar combinations of problems.
- **H6 — Local learning viability:** Useful learning and capability improvement can occur entirely on-device within specified resource budgets.

## What would count as evidence?

NEXORA must be compared with relevant symbolic reasoning, program synthesis, continual-learning, neuro-symbolic, and machine-learning baselines. Evaluation should report task accuracy, generalization, persistent storage, peak RAM, compute, latency, energy where measurable, capability reuse, verification failures, and regression rate.

A smaller disk footprint alone is not evidence of greater intelligence. A claimed advantage must be reproducible and measured under comparable conditions.

## Repository map

- [Theory](THEORY/core-theory.md) — central proposal and definitions.
- [Local-native architecture](ARCHITECTURE/local-native-intelligence.md) — on-device training and system design.
- [Validation plan](RESEARCH/validation-plan.md) — hypotheses, baselines, and experiments.
- [Roadmap](ROADMAP.md) — staged research milestones.

## Current status

This repository documents a proposed research direction. It does not yet contain a working general-purpose AI, validated self-improvement, or benchmark evidence of superiority. The first engineering milestone is a small, testable local prototype that learns and reuses a narrowly defined capability without damaging previously learned capabilities.

## Guiding principle

**The objective is not simply to build a smaller language model. It is to investigate a different mechanism for developing intelligence, with the entire learning and reasoning lifecycle running locally.**

## Contributions

Research criticism, relevant prior work, formal definitions, reproducible experiments, and counterexamples are welcome. Novelty and performance claims should be supported by evidence.

