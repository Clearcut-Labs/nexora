# Core Theory: Capability-Constructive Intelligence

## 1. Status and scope

Capability-Constructive Intelligence (CCI) is a proposed research framework. It is not an established field or a demonstrated replacement for neural language models. The proposal combines ideas that overlap with symbolic reasoning, program synthesis, abstraction learning, continual learning, formal verification, and Minimum Description Length (MDL).

The research question is whether treating reusable, verified capabilities as a primary unit of learning can yield useful generalization and resource advantages.

## 2. Central hypothesis

A system may acquire useful intelligence by constructing and refining reusable procedures for solving classes of problems, rather than storing a separate learned response for each encountered example.

A capability is a structured object with:
- a purpose and task domain;
- typed or otherwise constrained inputs and outputs;
- preconditions and postconditions;
- an implementation or composition of operations;
- dependencies on other capabilities;
- evidence, tests, and known limitations;
- a version and provenance record.

Capabilities may be symbolic rules, executable procedures, learned representations, or hybrids. The theory does not assume that all intelligence can be reduced to formal logic.

## 3. System state

Represent the system at time t as:

C_t = (K_t, O_t, G_t, V_t, B_t, E_t)

where:
- K_t is the capability and knowledge store;
- O_t is the set of primitive operations;
- G_t is the dependency and composition graph;
- V_t is the verification policy and accumulated evidence;
- B_t is the resource budget;
- E_t is the available experience and task history.

For an objective T, the system builds candidate solution procedures from available operations and capabilities.

A strategy-selection function evaluates candidates against expected correctness, constraint satisfaction, uncertainty, generalization potential, and resource consumption:

S* = argmax_{S in Candidates(T,C_t)} U(S | T,C_t)

The utility function must be task-appropriate and empirically calibrated. It must not treat the system's own confidence as proof of correctness.

## 4. Capability construction

When existing capabilities cannot solve a task, the system may search for a new procedure or abstraction. Candidate generation can use bounded program synthesis, rule induction, search, composition, or learned proposal mechanisms.

A candidate is not accepted merely because it solves the example that generated it. It must be evaluated on:
1. the originating task;
2. held-out variations;
3. counterexamples and adversarial cases;
4. neighboring tasks where reuse is expected;
5. regression tests for existing capabilities;
6. resource and safety constraints.

A capability's scope must be explicit. If evidence only supports a narrow domain, the system must not generalize its claim beyond that domain.

## 5. Verification and controlled updates

Let ΔK be a proposed capability update. An acceptance function A(ΔK) is one only when specified verification and improvement criteria pass; otherwise it is zero.

K_(t+1) = K_t ∪ A(ΔK)ΔK

In a practical implementation, updates should be versioned and reversible. New capabilities should first be evaluated in an isolated candidate environment. The active capability library should not be overwritten by unverified self-modifications.

Verification may combine formal proof for suitable properties, property-based testing, differential testing, held-out benchmarks, and human review. No single method establishes universal correctness.

## 6. Structural compression

The system should search for repeated structure across capabilities and experiences. Where several procedures share a verified common structure, it may propose a reusable abstraction.

A relevant objective is inspired by Minimum Description Length:

min_K [ L(K) + λ L(D | K) ]

where L(K) is the description length of the capability representation, L(D | K) is the description length of residual data or exceptions given that representation, and λ controls the trade-off.

Compression must preserve behavior within the declared scope. A shorter representation is not automatically better if it increases runtime, harms accuracy, or makes verification harder.

## 7. Local-native learning

CCI-L extends CCI with a local-native deployment and learning requirement. The core training, inference, memory, verification, and architecture-update processes are intended to run on the user's device.

The system still requires a defined initialization process: primitives, local training data, and foundational language or domain knowledge must come from somewhere. The proposal does not assume intelligence can arise from no data or prior structure.

After installation, new experiences and capability updates should be processed locally. Any optional network retrieval must be user-controlled and must not silently transmit private data.

## 8. Self-improvement

Self-improvement means proposing, testing, and adopting changes to the system's capabilities or learning procedures. It does not mean unrestricted self-rewriting.

Every proposed change should state:
- the expected benefit;
- the affected components;
- the evaluation set;
- the regression and safety checks;
- the resource cost;
- the rollback procedure.

Improvement is established only by measured outcomes on evaluation tasks, not by a self-reported judgment that the system has become smarter.

## 9. Limits and open questions

The proposal does not yet solve:
- open-ended language grounding and perception;
- efficient capability discovery in large search spaces;
- learning from ambiguous or contradictory evidence;
- reliable uncertainty estimation;
- transfer between very different domains;
- preventing capability-library bloat;
- the trade-off between compact storage and expensive search;
- the initial training and data requirements for broad competence.

These are central research problems, not minor implementation details.

## 10. Falsifiability

The proposal should be weakened or rejected if controlled experiments show that:
- capability reuse does not improve held-out performance;
- strategy selection offers no advantage over fixed baselines;
- updates cause unacceptable forgetting or regressions;
- storage reductions require disproportionate compute or accuracy loss;
- the system cannot construct useful capabilities beyond those explicitly supplied.

The theory's value depends on reproducible results, including negative results.
