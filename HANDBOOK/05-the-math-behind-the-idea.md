# 05 — The Math Behind the Idea

The equations in NEXORA are attempts to describe the idea more clearly. They are not proven laws of intelligence, and they are not yet part of a finished algorithm.

## 1. The system's memory

Imagine that the system has a collection of methods, basic operations, information about how methods connect, test results, a resource limit, and a record of past tasks.

We can describe that information with one expression:

\[
C_t = (K_t, O_t, G_t, V_t, B_t, H_t)
\]

The letters mean:

- \(K_t\): the capability library.
- \(O_t\): basic operations the system can use.
- \(G_t\): links between methods and their dependencies.
- \(V_t\): test rules and results.
- \(B_t\): the available resources, such as memory and computing time.
- \(H_t\): the system's history of tasks and learning.

The \(t\) simply means the system's state at a particular point in time.

## 2. Choosing a method

When the system receives a task, it could compare a few possible strategies and choose the one with the best expected result.

\[
S^* = \arg\max_{S \in \mathcal{S}} U(S)
\]

Here:
- \(S\) is one possible strategy.
- \(\mathcal{S}\) is the group of strategies being considered.
- \(U(S)\) is a score estimating how useful that strategy is.
- \(S^*\) is the strategy with the highest score.

The score could consider the chance of success, whether the method might work on related tasks, and how much computing time and memory it needs.

A more detailed example is:

\[
U(S) =
w_1 P(S) + w_2 G(S) + w_3 R(S)
- w_4 C(S) - w_5 M(S)
\]

In this example, \(P\) estimates success, \(G\) estimates generalization, \(R\) estimates future reuse, \(C\) is computing cost, and \(M\) is memory cost. The \(w\) values are weights that decide how much each part matters.

These scores would have to be tested and adjusted using real results. A system saying it is confident does not prove that it is right.

## 3. Deciding whether to keep a method

Let \(c\) be a new candidate capability. The system should only accept it if it passes the required tests.

\[
A(c) =
\begin{cases}
1 & \text{if the required checks pass}\\
0 & \text{if they do not}
\end{cases}
\]

A simple library update would be:

\[
K_{t+1} = K_t \cup \{c : A(c)=1\}
\]

This means that the new method is added only when it passes the acceptance rules. A real system would also need to record rejected candidates, versions, test results, and rollback information.

## 4. Combining methods

If one capability produces an output that another capability can use as an input, they may be connected:

\[
c_{\mathrm{combined}} = c_2 \circ c_1
\]

This means that the system runs \(c_1\) first and then passes its result to \(c_2\).

The connection only makes sense if the input and output formats match and the conditions for both methods are satisfied.

## 5. Making methods simpler

Suppose several methods contain the same steps. The system could try to create one shared method and use it in each place.

This is related to a research idea called Minimum Description Length (MDL). A simplified version is:

\[
\text{Best description} =
\arg\min_a [L(a) + \lambda L(D \mid a)]
\]

Here, \(a\) is a possible shared method, \(L(a)\) measures how much space it takes to describe it, and \(L(D \mid a)\) measures how much extra information is still needed to describe the original methods after using it. The value \(\lambda\) controls the balance.

This does not mean that the smallest system is always the best. A shorter method might run more slowly or be harder to check.

## What these equations do not prove

Equations help make a theory more exact, but they do not show that the theory works. The scoring rules, search process, tests, and learning system still have to be designed and evaluated.

**Next chapter:** [A local-first AI](06-local-first-design.md)
