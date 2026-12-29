# 08 — Research That Came Before

NEXORA is connected to several existing areas of AI research. Reading this work matters because it helps show which parts of the proposal are already known and where a new contribution might exist.

## Program synthesis

Program synthesis studies how to create programs from examples or descriptions of what a program should do.

This connects to NEXORA because a capability could be a small program or procedure that solves a certain type of task.

One important system is **DreamCoder**. It learns a library of reusable program pieces from solved problems and uses that library to help solve other problems. This is a close comparison for NEXORA. The project needs to explain what it adds beyond this kind of learned program library.

## Inductive logic programming

Inductive logic programming, or ILP, studies how a computer can learn logical rules from examples and background information.

This is useful to NEXORA because a capability could be represented as a set of rules that works on more than one example.

## Meta-learning

Meta-learning is often described as learning how to learn. One goal is to help a system adapt to a new task using fewer examples.

NEXORA has a related question: could it learn which reasoning methods are useful for different kinds of tasks?

## Continual learning

Continual learning studies how an AI can learn new tasks over time without losing what it learned before.

This matters because a system that keeps adding and changing capabilities could accidentally damage older methods.

## Formal verification and program checking

Formal verification studies ways to check whether a system meets a clear set of rules or requirements. Program synthesis research also studies how examples and counterexamples can guide the creation of programs.

NEXORA uses this as a starting point for thinking about how a new capability could be tested before being accepted.

## Minimum Description Length

Minimum Description Length, or MDL, is a way to think about balancing a simple explanation with how well it describes the data.

This connects to the idea of finding common patterns across methods and storing them in a simpler form.

## What does this mean for NEXORA?

These fields already contain many of the ideas that NEXORA is exploring. The project should not claim that program reuse, learning rules, adaptation, verification, or compression are new on their own.

The research task is to define the full CCI approach and test whether the way these parts are organized provides a useful result.

The [references page](../REFERENCES.md) has links to papers and further reading.

**Next chapter:** [Limits and open questions](09-limits-and-open-questions.md)
