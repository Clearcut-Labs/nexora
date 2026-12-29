# NEXORA Research Validation Plan

**Status:** Proposed experiments. No results are claimed in this document.

## Goal

The goal is to find out whether a system built around reusable capabilities offers a measurable benefit over simpler approaches.

The first tests should be small and easy to repeat.

## Main hypotheses

### H1 — Reuse helps on related tasks
A method created from some tasks should help solve new tasks that share the same basic structure.

**Measure:** accuracy on held-out tasks, how often the method is reused, and how many examples were needed.

### H2 — Choosing strategies helps
A system that selects a strategy based on the task should do better than one that always uses the same strategy.

**Measure:** accuracy, time, computing cost, and failure rate.

### H3 — Updates do not break older methods
Adding a new capability should improve the target task without causing large losses on previous tasks.

**Measure:** new-task performance, regression rate, and rollback rate.

### H4 — Shared methods can reduce duplication
Combining repeated parts into shared capabilities should reduce storage without making the system much slower or less accurate.

**Measure:** disk usage, memory, execution time, verification time, and accuracy.

### H5 — Methods can be combined
A system should be able to combine capabilities to solve some tasks whose exact combinations were not present in training.

**Measure:** success on held-out combinations and search cost.

### H6 — The system can run locally
The main learning, storage, reasoning, and verification steps should work without network access.

**Measure:** network independence, installation size, peak RAM, CPU/GPU use, latency, training time, and persistent storage.

## First experiment

1. Choose a small group of symbolic or mathematical tasks.
2. Define a small set of primitive operations.
3. Give the system training examples.
4. Let it create a candidate method.
5. Test that method on new examples and counterexamples.
6. Combine it with another method.
7. Test a new combination.
8. Restart the system and check that its saved methods remain available.
9. Compare with fixed rules and a relevant synthesis baseline.
10. Record all failures and resource use.

## Fair testing rules

- Keep training, validation, and final test examples separate.
- Do not let the system access final test examples while building capabilities.
- Use the same task definitions for each comparison.
- Record the hardware and software versions.
- Repeat tests when randomness is involved.
- Report unsuccessful trials as well as successful ones.
- Measure storage and memory separately.
- Do not describe a test result as a proof of universal correctness.

## What would count as a useful result?

A useful result would show that a capability learned from one group of tasks helps on new related tasks, that combining capabilities works on new combinations, and that the benefit is larger than the extra search and testing cost.

The success thresholds should be written down before the experiment begins.

## What would weaken the idea?

The theory would need to change if reuse offers no benefit, if strategy selection does not beat fixed strategies, if the capabilities fail on new examples, or if verification and resource costs outweigh the improvements.

Negative results should be published in the research record.
