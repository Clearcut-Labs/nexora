# CCI-L: Local-Native Architecture

**Status:** Proposed design. This document describes a possible architecture, not a working implementation.

## 1. Goal

CCI-L is the local-first version of Capability-Constructive Intelligence. Its goal is to keep the main reasoning process, capability library, learning, verification, and updates on the user's own computer.

The design does not require cloud inference or remote training for its core operation. Any optional network access should be visible and controlled by the user.

## 2. Possible system parts

| Part | Responsibility |
| --- | --- |
| Task interface | Turns a user request into a structured task and constraints |
| Strategy selector | Chooses a way to approach the task |
| Capability library | Stores reusable methods, versions, tests, and limits |
| Capability builder | Proposes new methods by combining operations or learning from examples |
| Verification system | Checks candidates on tests, held-out tasks, and formal properties where possible |
| Library manager | Tracks dependencies, updates, and rollback |
| Local storage | Keeps task history and learned capabilities on the device |

A small language model could be used as an optional local interface. It would not have to be the main reasoning engine.

## 3. Local learning process

1. Receive a task or a new example.
2. Describe the task and its constraints.
3. Search the existing capability library.
4. Select a strategy.
5. Reuse, combine, or create a candidate method.
6. Test the candidate in an isolated environment.
7. Check whether it causes regressions.
8. Save an accepted method with its evidence and version history.
9. Keep failed candidates separate from the trusted library.

## 4. Initial knowledge

A local system still needs a starting foundation. This may include primitive operations, a way to represent tasks and rules, example data, and language or domain knowledge.

The system cannot learn broad language and world knowledge from nothing. The amount and type of initial training required are research questions.

## 5. Resource targets

An installation size of around 8 GB has been discussed as a possible target. It is not a measured result.

The following measures should be kept separate:

- Installation size.
- Size of the saved capability library.
- Peak RAM during use.
- Peak RAM during learning.
- CPU and GPU usage.
- Time required to construct and test a capability.
- Response latency.
- Energy use where it can be measured.
- Accuracy and transfer to new tasks.

The system should not trade away correctness just to meet a file-size target.

## 6. Privacy and control

- Private prompts and files should stay local by default.
- Optional network access should be clear and user-controlled.
- Users should be able to inspect, export, pause, and delete stored information.
- Updates should be versioned and reversible.
- Executable capabilities should have limited permissions.
- External or destructive actions should require approval.

## 7. First prototype

The first prototype should use a small family of tasks where correctness can be checked. It should show that the system can create one reusable capability, test it on held-out examples, combine it with another capability, and keep it after restarting.

Only after that works should the project expand to larger tasks.
