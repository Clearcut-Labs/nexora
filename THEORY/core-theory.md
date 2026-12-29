<p align="center"><img src="https://raw.githubusercontent.com/Clearcut-Labs/.github/main/profile/assets/clearcut-avatar.svg" alt="Official Clearcut Labs mark" width="64"><br><sub>CLEARCUT LABS · NEXORA RESEARCH</sub></p>

# Core Theory: Capability-Constructive Intelligence

**Status:** Proposed theory. This is a research framework, not an established field, tested algorithm, or working AI system.

## 1. The main question

Capability-Constructive Intelligence (CCI) is a proposed way of thinking about how an AI system could learn and improve.

The idea is to make reusable problem-solving methods an important part of the system. Instead of only storing an answer or relying on a fixed set of methods, the system would try to build a new method when it needs one, test it, and reuse it if it works.

The main research question is:

> Can an AI system build reusable methods for groups of problems, test whether those methods work on new examples, and combine them to solve harder tasks?

CCI is connected to existing work in symbolic AI, program synthesis, inductive logic programming, meta-learning, continual learning, formal verification, and information compression. The theory does not claim to have invented these fields. It needs to be compared carefully with them.

## 2. What is a capability?

A capability is a method that can be used on more than one task. It is more than a saved answer.

A capability could be described as:

\[
c = (I,O,P,Q,\Pi,D,\Sigma,T,\rho,v)
\]

Where:

- \(I\): the inputs it needs.
- \(O\): the outputs it should produce.
- \(P\): conditions that must be true before it runs.
- \(Q\): conditions expected to be true after it runs.
- \(\Pi\): the steps, rules, or program that make it work.
- \(D\): other capabilities it depends on.
- \(\Sigma\): the tasks it is designed to handle.
- \(T\): tests and evidence.
- \(\rho\): where the method came from.
- \(v\): its version.

The exact format is still open. The important point is that the method should have a clear purpose, limits, and record of how it was checked.

## 3. The system's state

A CCI system would need to keep track of more than its list of capabilities. It would also need to know how those capabilities connect, what tests they passed, what resources are available, and what it has learned from earlier tasks.

One possible way to describe the system at time \(t\) is:

\[
C_t = (K_t,O_t,G_t,V_t,B_t,H_t)
\]

- \(K_t\): the capability library.
- \(O_t\): the basic operations the system can use.
- \(G_t\): the links between capabilities.
- \(V_t\): test rules and results.
- \(B_t\): available resources, such as memory and computing time.
- \(H_t\): the system's task and learning history.

The \(t\) means the state at a particular point in time.

## 4. Choosing a strategy

When a new task arrives, the system could compare different ways of solving it. It might reuse a capability, combine a few capabilities, search for a solution, or try to build a new method.

A simple strategy-selection equation is:

\[
S^* = \arg\max_{S \in \mathcal{S}(T,C_t)} U(S \mid T,C_t,B_t)
\]

Here, \(T\) is the task, \(C_t\) is the current system state, \(B_t\) is the resource budget, and \(U\) is a score estimating how useful a strategy might be.

One possible score is:

\[
U(S) =
w_1P_{\mathrm{success}}(S)
+w_2G(S)
+w_3R(S)
-w_4C_{\mathrm{compute}}(S)
-w_5C_{\mathrm{memory}}(S)
-w_6C_{\mathrm{risk}}(S)
\]

The parts of this equation represent:
- The estimated chance that the strategy will work.
- Whether it may work on related problems.
- Whether the method could be useful again later.
- How much computing power and memory it needs.
- Any risks or limits connected to using it.

The \(w\) values are weights that decide how important each part is. They would need to be tested and adjusted. A system saying it is confident does not prove that it is correct.

## 5. Building a new capability

If the current methods do not solve a task, the system could try to build a new one.

There are a few possible ways to do this:

### A. Combine existing operations

The system could connect smaller operations to create a longer method. For example, one operation could sort information and another could check whether the result follows a rule.

### B. Learn a rule from examples

The system could look for a pattern in examples and try to express that pattern as a rule. This is related to inductive logic programming.

### C. Generate a small program

The system could search through a limited set of possible programs and look for one that meets a task's requirements. This is related to program synthesis.

### D. Break the task into smaller parts

The system could split a large problem into smaller problems and try to connect methods that solve each part.

These are possible building blocks, not new techniques invented by NEXORA. The research needs to find out which combinations are useful and how they should be controlled.

## 6. Testing before accepting a capability

A candidate method should not be accepted just because it solved the example that caused the system to create it.

It should be checked on:
1. The original task.
2. New examples that were not used to build it.
3. Cases that might cause it to fail.
4. Similar tasks where it should also work.
5. Older tasks, to make sure it has not broken anything.

Let \(A(c)\) be the acceptance rule for a candidate capability:

\[
A(c)=
\begin{cases}
1 & \text{if every required check passes}\\
0 & \text{if one or more required checks fail}
\end{cases}
\]

A simple update to the capability library would be:

\[
K_{t+1}=K_t\cup\{c:A(c)=1\}
\]

This means that only accepted candidates are added to the active library. A real system would also need to store failed attempts, version history, and rollback information.

Passing a set of tests does not prove that a method works in every possible situation. It only provides evidence for the situations that were tested. A mathematical proof is possible for some kinds of problems, but not all of them.

## 7. Combining capabilities

A more advanced system could connect smaller capabilities to create a larger one.

\[
c_{\mathrm{new}}=c_2\circ c_1
\]

This means that the output of \(c_1\) becomes the input for \(c_2\).

The connection only works if the methods are compatible. Their input and output formats must match, and the conditions for each method must be met.

The system could store these connections in a graph. Each capability would be a point in the graph, and each connection would show that one capability depends on another.

This could make it easier to reuse methods, but it also creates a risk: changing one basic capability might affect many others. The system would need to know which methods depend on the one being changed and test them again.

## 8. Finding shared patterns and simplifying the library

If several capabilities use the same steps, the system could try to create one shared method instead of storing the same steps repeatedly.

This is related to the Minimum Description Length principle. A simplified version is:

\[
a^*=\arg\min_a\left[L(a)+\lambda L(D\mid a)\right]
\]

Here, \(a\) is a possible shared method, \(L(a)\) is the size of its description, and \(L(D\mid a)\) is the information still needed to describe the original methods after using it. The value \(\lambda\) controls the balance.

This idea could help reduce repeated information, but a shorter description is not always better. It could make the system slower or harder to test. The full cost of storage, computing time, and verification should be measured.

## 9. Learning which strategies work best

The system might also learn which strategies are useful for different types of tasks.

For example, it could learn that one type of problem is usually easier to solve with a rule, while another type is better handled by combining smaller methods.

This would be a higher-level learning process. It is related to meta-learning, which studies how systems can learn to adapt to new tasks.

A policy could be represented as:

\[
\pi_\theta(S\mid T,C_t,B_t)
\]

This describes a policy that estimates which strategy to use based on the task, the current system state, and the available resources.

The policy would need to be tested on tasks it was not trained on. Otherwise, it might just memorize the examples used to teach it.

## 10. Controlled self-improvement

A later version of CCI could try to improve parts of its own method-building process.

For example, it might discover a better way to search for capabilities or a better way to organize them. But a system changing its own design creates risks.

A safer process would be:

1. The system suggests a change.
2. The change is tested separately from the main system.
3. It is compared with the previous version.
4. It is checked for mistakes, regressions, and extra resource use.
5. It is accepted only if it passes the agreed tests.
6. The old version remains available in case the change needs to be reversed.

The system should not be able to remove its own testing rules just to make an update pass.

## 11. Local-Native CCI-L

CCI-L is the local-first version of the proposal. The goal is to keep the main reasoning, learning, capability library, testing, and updates on the user's own computer.

The system would still need a starting point: basic operations, a way to represent tasks, examples or training data, and some language or subject knowledge. It cannot learn everything from nothing.

A small language model could be used as an optional local interface to understand written requests. The main capability system could still be separate from that model.

An installation goal around 8 GB has been discussed. This is a target, not a result. The project would need to measure installation size, memory, computing power, speed, training time, energy use, and accuracy separately.

## 12. Main research questions

The theory leads to several questions:

- Can the system create a method that works on new examples, not only the ones it has seen?
- Can it decide when to reuse an old method and when to build a new one?
- Can it combine methods to solve a problem it has not seen before?
- Can it make the library smaller without making the system worse?
- Can it learn new methods without damaging older ones?
- Can the full process run locally within a reasonable resource budget?

## 13. What could prove the idea is not useful?

The theory should be changed or rejected if experiments show that:
- Reusing capabilities does not improve results on new tasks.
- Choosing strategies does not work better than using a fixed strategy.
- New capabilities fail when the examples change.
- Combining methods does not help solve new problems.
- Testing each method costs too much time or computing power.
- Making the library smaller also makes it much less accurate or slower.
- The system cannot create useful methods beyond the methods it was already given.

These are important tests. The project should not ignore negative results.

## 14. How this connects to earlier research

Several parts of CCI are already studied in other fields. DreamCoder, for example, learns reusable program parts from solved problems. Inductive logic programming learns rules from examples. Meta-learning studies how systems adapt to new tasks. Formal synthesis studies how programs can be built from specifications and examples.

NEXORA needs to explain exactly what is different about its full design and whether that difference helps. See [References](../REFERENCES.md) for the research papers.

## 15. Current status

CCI and CCI-L are still proposals. The NEXORA repository contains research documents, a possible design, a handbook, and a testing plan. It does not yet contain a working AI system, a trained model, or benchmark results.

The next step is a small experiment: build one reusable method, test it on new examples, combine it with another method, and measure whether the combination helps.
