# NEXORA Roadmap

This roadmap describes possible research stages. A stage should only be marked complete when the work has been done and its results are documented.

## Stage 0 — Explain the idea
- [x] Write an initial CCI theory.
- [x] Describe a possible local-native direction.
- [x] Create a beginner-friendly handbook.
- [x] Build a research reference list.
- [ ] Finish a careful review of the closest prior work.
- [ ] Define what would count as a distinct contribution.

## Stage 1 — Define a small capability system
- [ ] Choose a narrow task family.
- [ ] Define a capability record and version format.
- [ ] Define a small set of primitive operations.
- [ ] Define how capabilities connect.
- [ ] Define the rules for accepting or rejecting a candidate.

## Stage 2 — Build a basic prototype
- [ ] Implement a local capability library.
- [ ] Add a simple method builder.
- [ ] Add tests and counterexample checks.
- [ ] Keep candidate methods separate from trusted methods.
- [ ] Save and reload capabilities after restart.

## Stage 3 — Test learning and reuse
- [ ] Test on held-out examples.
- [ ] Test reuse on related tasks.
- [ ] Test combining two or more capabilities.
- [ ] Compare with fixed-rule and program-synthesis baselines.
- [ ] Record accuracy, time, and resource use.

## Stage 4 — Test updates and compression
- [ ] Add dependency tracking.
- [ ] Add regression tests and rollback.
- [ ] Test whether shared abstractions reduce duplication.
- [ ] Measure storage, RAM, runtime, and verification cost.
- [ ] Test whether learning causes forgetting.

## Stage 5 — Test local operation
- [ ] Run the system with network access disabled.
- [ ] Measure installation and saved-library size.
- [ ] Measure CPU/GPU use, RAM, latency, and energy.
- [ ] Document the required initial knowledge and training data.

## Longer-term research question

Can a compact, local system become more useful by creating and reusing verified methods, while staying reliable and within a practical resource limit?

No stage should be marked complete based on a plan alone. Results need to be reproducible.
