# CCI-L: Local-Native Intelligence Architecture

## Objective

CCI-L is the local-native extension of Capability-Constructive Intelligence. Its defining requirement is that the system's core training, inference, learning, memory, verification, and architectural improvement execute on the user's computer.

No cloud inference or remote training service is required for core operation.

## 1. Local system components

### Foundational substrate
A small initial set of primitives, domain knowledge, language capabilities, and learning mechanisms. The initialization package and its provenance must be documented. A system cannot acquire broad language and world knowledge from nothing.

### Language and objective interface
Converts user input into structured objectives, constraints, references, and uncertainty. This component may use a compact local language model or another local language-processing mechanism. Using a small model as an interface does not require making it the central intelligence architecture.

### Reasoning and strategy engine
Chooses among deduction, induction, abduction, constraint solving, decomposition, search, and capability composition where appropriate. Strategy selection should account for expected quality and resource limits.

### Capability engine
Stores, composes, proposes, and evaluates reusable capabilities. Each capability includes a declared scope and evidence.

### Learning engine
Processes local experiences, proposes capability updates, and performs incremental learning. Training data and updates remain on-device by default.

### Verification engine
Runs formal checks where possible, unit and property-based tests, counterexample search, held-out evaluation, and regression suites.

### Compression and knowledge store
Stores capability definitions, dependencies, provenance, evidence, and domain knowledge. Deduplication and abstraction are performed only when behavior is preserved.

### Architecture manager
Runs candidate updates in an isolated environment, compares results with the active version, and accepts or rolls back changes. It cannot bypass verification policy.

## 2. Local learning lifecycle

1. Receive an objective or new local experience.
2. Normalize the objective and identify constraints.
3. Select a reasoning strategy under the current resource budget.
4. Solve using existing capabilities where possible.
5. If needed, generate candidate capabilities or compositions.
6. Verify candidate behavior and test generalization.
7. Compress repeated structures where beneficial.
8. Evaluate proposed updates against regression tests.
9. Commit an accepted, versioned update to local storage.
10. Record provenance and evaluation results.

The user should be able to inspect, export, pause, reset, and delete learned data.

## 3. Locality and privacy

Core operation must not depend on a network connection. Network access, if later introduced for optional information retrieval or package updates, must be explicit, narrowly scoped, and visible. Private prompts, files, learned data, and capability stores must not be uploaded without informed user action.

A local system should also document telemetry behavior, update checks, crash reporting, and any third-party dependencies.

## 4. Resource model

The initial target is an installation footprint no larger than 8 GB. This is a design target, not a measured result.

Track these independently:
- installation size on disk;
- persistent capability and knowledge storage;
- peak RAM during inference;
- peak RAM during training;
- CPU/GPU/NPU utilization;
- energy use where measurable;
- latency and throughput;
- accuracy and generalization.

The system should support bounded training schedules and resource-aware operation. It must not silently trade away correctness to satisfy a storage target.

## 5. Safety and integrity

- Candidate self-modifications run in isolation.
- Updates are versioned and reversible.
- The active system cannot remove its own verification requirements.
- Capability permissions are explicit.
- Executable capabilities run with least privilege.
- User data access is permissioned and auditable.
- Destructive or external actions require appropriate user authorization.

## 6. Prototype boundary

The first prototype should be narrow rather than pretending to be a general assistant. A suitable demonstration domain is a constrained family of symbolic or mathematical tasks where correctness can be checked.

The prototype should demonstrate local training, discovery of a reusable capability, transfer to held-out variations, regression testing, persistence across restarts, and measured resource use.
