# Research Validation Plan

## Purpose

This document defines experiments needed to evaluate CCI-L. All claims should be treated as hypotheses until supported by reproducible results.

## Hypotheses and tests

### H1 — Capability reuse
Train or construct a capability from a subset of tasks. Test whether it improves performance on held-out tasks sharing the same underlying structure.

**Measure:** held-out accuracy, transfer gain, number of examples required, capability reuse frequency.

### H2 — Adaptive strategy selection
Compare a task-aware strategy selector with fixed-strategy systems using the same underlying operations and resource limits.

**Measure:** accuracy, latency, compute, failure rate, and strategy-selection overhead.

### H3 — Safe structural improvement
Compare the active system before and after accepted capability updates across both new and previously learned tasks.

**Measure:** improvement on target tasks, regression rate, retained performance, rollback frequency.

### H4 — Structural compression
Compare capability libraries before and after abstraction and deduplication.

**Measure:** bytes on disk, runtime memory, execution cost, accuracy, verification complexity, and exception count.

### H5 — Compositional generalization
Hold out combinations of capabilities during development and evaluate whether the system can solve them by composing previously learned components.

**Measure:** held-out combination accuracy, search cost, and dependence on task-specific examples.

### H6 — Local learning viability
Run training, inference, memory updates, and verification on a device with network access disabled.

**Measure:** network independence, peak RAM, CPU/GPU usage, training time, energy where measurable, and persistent storage.

## Baselines

Select and document relevant baselines:
- conventional symbolic systems;
- program synthesis systems;
- inductive logic programming;
- continual-learning methods;
- neuro-symbolic systems;
- suitable compact neural or language-model baselines.

Comparisons must use equivalent tasks, data splits, and disclosed resource budgets. Where a baseline cannot be run locally, distinguish architectural comparison from direct hardware-matched comparison.

## Experimental controls

- Pre-register task definitions and primary metrics where practical.
- Separate training, validation, and test sets.
- Prevent test examples from entering the capability store.
- Report multiple seeds where stochasticity exists.
- Include negative and failed results.
- Record exact hardware, software versions, and configuration.
- Measure disk footprint and RAM separately.
- Report accuracy alongside compression and compute.
- Use independent evaluation where possible.

## Initial prototype experiment

Build a small local system for a constrained task family.

1. Provide a small set of primitive operations.
2. Train or induce one reusable capability from training examples.
3. Verify the capability against held-out examples and counterexamples.
4. Compose it with existing capabilities to solve unseen combinations.
5. Restart the application and confirm that the capability persists locally.
6. Learn a second capability and run regression tests on the first.
7. Compare storage, RAM, runtime, and accuracy with a non-compressed baseline.
8. Repeat with multiple seeds and publish the results.

## Success criteria

Set quantitative thresholds before running each experiment. Do not define success after seeing results. A storage reduction is only useful if task performance, reliability, and compute costs remain acceptable.

## Reporting

Each result should include:
- hypothesis and protocol;
- hardware and software environment;
- dataset provenance and splits;
- baseline configuration;
- raw measurements;
- analysis scripts;
- limitations and deviations;
- reproducibility instructions.
