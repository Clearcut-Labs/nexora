<!-- NEXORA · Clearcut Labs -->
<p align="center">
  <img src="https://raw.githubusercontent.com/Clearcut-Labs/.github/main/profile/assets/clearcut-avatar.svg" alt="Official Clearcut Labs mark" width="74">
  <br><sub>CLEARCUT LABS · RESEARCH PROJECT</sub>
</p>
<p align="center"><img src="assets/nexora-banner.svg" alt="NEXORA · Intelligence that builds itself" width="100%"></p>
<p align="center">
  <img src="https://img.shields.io/badge/STATUS-THEORY%20%26%20RESEARCH-54EBCB?style=for-the-badge&labelColor=071219" alt="Theory and research">
  <img src="https://img.shields.io/badge/FOCUS-LOCAL--NATIVE-9BFFE5?style=for-the-badge&labelColor=071219" alt="Local-native">
  <img src="https://img.shields.io/badge/STUDIO-CLEARCUT%20LABS-92AAA5?style=for-the-badge&labelColor=071219" alt="Clearcut Labs">
</p>
<p align="center"><strong>A research project about an AI that could learn by building and reusing ways to solve problems.</strong><br>A theory to explore and test, not a finished AI system.</p>
<p align="center">
  <a href="HANDBOOK/README.md">Read the handbook</a> ·
  <a href="THEORY/core-theory.md">Core theory</a> ·
  <a href="REFERENCES.md">Research references</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="assets/BRAND.md">Visual identity</a>
</p>

---

## What is NEXORA?

NEXORA is an artificial intelligence research project maintained under **[Clearcut Labs](https://github.com/Clearcut-Labs)**. It explores an idea called **Capability-Constructive Intelligence (CCI)**.

The main question behind the project is:

> Could an AI become better at solving problems by learning how to build, check, and reuse its own problem-solving methods?

Many AI systems learn patterns from large amounts of data. NEXORA looks at another part of learning: instead of only learning an answer, could a system learn a method that works for a whole group of problems?

For example, there is a difference between remembering the answer to one math problem and learning a method that can solve many similar problems. CCI explores whether an AI could build a library of methods like that, test them, and use them again later.

This is a research idea. It has not been proven to work, and it is not being presented as a replacement for today's AI systems.

## The idea in six steps

A system based on CCI could follow a cycle like this:

1. **Understand** the problem and what a good answer needs to do.
2. **Choose** a way to approach it.
3. **Build** a new method when the current ones are not enough.
4. **Test** the method on new examples and cases where it might fail.
5. **Organize** useful methods and look for ways to simplify them.
6. **Reuse** methods that passed testing on future problems.

<p align="center"><img src="assets/cci-cycle.svg" alt="The proposed NEXORA capability learning cycle" width="100%"></p>

The important part is testing. A method should not be trusted just because it worked once. It should be checked on problems it has not already seen.

## How could the idea work?

NEXORA treats a reusable method as a **capability**. A capability could include what it is for, what information it needs, what steps it follows, what result it should produce, what it depends on, and which tests it has passed.

The system would keep these capabilities in a library. When it gets a new problem, it could reuse a method it already has, combine a few methods, adjust an existing method, or try to build a new one.

A simple way to describe the idea is:

\[
\text{Problem} \rightarrow \text{Method} \rightarrow \text{Test} \rightarrow \text{Reuse}
\]

This is a way to explain the idea, not a working algorithm. The exact design still needs to be worked out and tested. The [handbook](HANDBOOK/README.md) explains the idea step by step, and the [core theory](THEORY/core-theory.md) goes into the details.

## Start here

| Page | What it explains |
| --- | --- |
| [NEXORA Handbook](HANDBOOK/README.md) | A guide to the full idea, written for readers who are new to AI |
| [Clearcut Labs and NEXORA](HANDBOOK/00-clearcut-labs-and-nexora.md) | The studio, its projects, and how NEXORA fits in |
| [Core Theory](THEORY/core-theory.md) | The proposed model and its equations |
| [Local-Native Architecture](ARCHITECTURE/local-native-intelligence.md) | How a local version could be organized |
| [Research Plan](RESEARCH/validation-plan.md) | How the main ideas could be tested |
| [References](REFERENCES.md) | Papers and research behind the project |
| [Roadmap](ROADMAP.md) | Possible next steps |

## Why Prism AI is part of this project

**[Prism AI](https://github.com/Clearcut-Labs/Prism-Ai) is the flagship product of Clearcut Labs.** It also helped organize the NEXORA research work by helping collect ideas, structure notes, organize references, and turn early thoughts into a set of research documents.

The two projects have different jobs:

- **Prism AI** is a Clearcut Labs product and a workspace that helped organize the research.
- **NEXORA** is the theory being explored in this repository.

Prism AI is not the NEXORA reasoning engine, and its involvement does not prove that CCI works. The theory still needs its own research, testing, and results.

## What NEXORA is right now

NEXORA is currently a theory and research project. The repository contains written research, a proposed architecture, a handbook, and a plan for testing the idea.

It does **not** contain a working NEXORA AI, a trained model, or benchmark results. The goal is to work toward a small prototype that can test one part of the idea before making bigger claims.

The local version is called **CCI-L**. It is intended to run its main learning, reasoning, memory, and testing processes on the user's own computer. An installation goal of around **8 GB** has been discussed, but this is only a target. It has not been measured or achieved.

## Research rules

- Be clear about what is an idea and what has actually been built.
- Compare the theory with existing research before claiming something is new.
- Test methods on examples they were not built from.
- Keep track of failures as well as successes.
- Make system changes reviewable and reversible.
- Do not claim that NEXORA is smarter than existing AI without fair testing.

## Project information

| Field | Detail |
| --- | --- |
| Project | NEXORA |
| Research direction | Capability-Constructive Intelligence (CCI) |
| Local version | CCI-L |
| Organization | [Clearcut Labs](https://github.com/Clearcut-Labs) |
| Project maintainer | [@akahn30](https://github.com/akahn30) |
| Flagship product | [Prism AI](https://github.com/Clearcut-Labs/Prism-Ai) |

<p align="center">
  <img src="assets/nexora-mark.svg" alt="NEXORA project mark" width="64"><br>
  <strong>NEXORA</strong><br>
  <sub>Intelligence that builds itself. A theory to be tested.</sub>
</p>
