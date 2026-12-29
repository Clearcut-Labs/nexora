# 04 — How It Could Work

This chapter describes one possible design for a CCI-style system. It is a proposal, not a working program.

## Step 1: Understand the problem

The system first needs to work out what the user is asking, what information is available, and what a correct result should look like.

A language model could help translate a normal sentence into a structured task. But the language interface does not have to be the main reasoning system.

## Step 2: Look at the methods it already has

The system checks its capability library. It might find one method that solves the task or several methods that can be combined.

Using a method that already works is usually better than building another one from scratch.

## Step 3: Choose a strategy

The system could use different approaches depending on the task:
- Logic and deduction.
- Learning a rule from examples.
- Breaking a large task into smaller tasks.
- Searching through possible solutions.
- Building a small program from a specification.
- Combining methods that have already been tested.

The system would need to limit how much time and computing power it spends searching.

## Step 4: Build a candidate method

If the existing library is not enough, the system could try to build a new method. It might combine smaller operations or use examples to find a rule.

At first, this should happen in a limited testing area, not in the active system.

## Step 5: Test it

The candidate should be tested on new examples, difficult cases, and examples that might prove it wrong. It should also be checked against existing tasks.

A method that only works on the example it was created from has not shown that it can generalize.

## Step 6: Save it or reject it

If the method passes the required checks, the system could save it with its test results and version history. If it fails, the system should reject it or keep it as an untrusted experiment.

## Step 7: Reuse and improve

Later, the system might use that method again. It could also discover that two methods share a pattern and create a simpler method that represents both.

That new method would need its own tests. Shorter code is not automatically better code.

## A possible system layout

A first version could have these parts:

| Part | Job |
| --- | --- |
| Task reader | Turns a request into a clear task |
| Strategy selector | Chooses how to approach it |
| Capability builder | Tries to create a new method |
| Test system | Checks the candidate |
| Capability library | Stores trusted methods |
| Update manager | Controls changes and rollback |

## Why keep changes controlled?

If a system can change its own methods, a bad update could damage something that used to work. Every update should be tested before it becomes part of the main system. The update process should also be reversible.

**Next chapter:** [The math behind the idea](05-the-math-behind-the-idea.md)
