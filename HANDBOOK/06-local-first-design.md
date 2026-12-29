# 06 — A Local-First AI

One of the goals discussed for NEXORA is that it should be able to run on a person's own computer.

The local version of the proposal is called **CCI-L**.

## What does local-first mean?

A local-first system does its main work on the user's device. It does not need to send every question to a remote AI service.

For CCI-L, the goal would be to keep these parts local:
- The main reasoning process.
- The capability library.
- Learning and updates.
- Testing and verification.
- Stored task history, if the user chooses to keep it.

The user should be able to inspect and manage what the system saves.

## Could it use a language model?

Possibly. A small local language model could help turn a normal written request into a structured task.

That does not mean the whole reasoning system has to be a language model. The language interface and the capability system could be separate parts.

This is one possible design choice. It still needs to be compared with other ways of understanding user requests.

## It cannot start from nothing

A local system still needs some starting point. It needs basic operations, a way to represent information, examples or training data, and enough language or subject knowledge to understand tasks.

The idea is not that intelligence appears without any information. The research question is whether the system can build useful new methods from the foundation it starts with.

## The 8 GB target

An installation size around 8 GB has been discussed as a possible target. It has not been measured or achieved.

Storage is only one part of performance. The project would also need to measure:
- How much RAM it needs while running.
- How much CPU or GPU power it uses.
- How long learning and testing take.
- How quickly it answers.
- How much energy it uses.
- How accurate it is on the tasks being tested.

A small installation does not automatically mean a capable AI.

## Privacy and control

A local-first design should not quietly upload private data. Any optional network access should be clear to the user, and important system changes should be visible and reversible.

**Next chapter:** [How to test the theory](07-how-to-test-the-theory.md)
