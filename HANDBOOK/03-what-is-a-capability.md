# 03 — What Is a Capability?

A capability is a method that can be used more than once. It is not just an answer saved in a file.

For example, a calculator can use an addition operation on many different pairs of numbers. The operation is reusable because it describes a method, not one fixed answer.

NEXORA explores whether an AI system could build and maintain a larger library of methods like this.

## What would a capability contain?

A useful capability record could include:

| Part | What it means |
| --- | --- |
| Name | What the method is called |
| Purpose | What problem it is meant to solve |
| Inputs | What information it needs |
| Outputs | What result it should return |
| Conditions | What must be true before it is used |
| Procedure | The steps or rules it follows |
| Dependencies | Other methods it needs |
| Scope | The types of problems it is meant to handle |
| Tests | Examples and edge cases used to check it |
| Limits | Situations where it may not work |
| History | Where it came from and which version it is |

## Why include limits?

A method should not be used for every problem just because it worked in one situation.

For example, a method for sorting whole numbers might not work correctly on words or decimal values unless it was designed for them. Its scope should make that clear.

## How does it get trusted?

A possible capability should be checked on:
- The problem that led to its creation.
- New examples that were not used to create it.
- Cases that might cause it to fail.
- Related problems where it is expected to work.
- Older tasks, to make sure the new method has not caused other problems.

Some properties can be proven mathematically. Others can only be tested on a set of examples. The system should be honest about the difference.

## Why store methods instead of only answers?

A reusable method could help with many future tasks. It might also make the system's work easier to inspect. But a library can become too large or complicated, so NEXORA would need a good way to organize, combine, and remove outdated methods.

**Next chapter:** [How it could work](04-how-it-could-work.md)
