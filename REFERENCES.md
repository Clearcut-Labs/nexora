<p align="center"><img src="https://raw.githubusercontent.com/Clearcut-Labs/.github/main/profile/assets/clearcut-avatar.svg" alt="Official Clearcut Labs mark" width="56"><br><sub>CLEARCUT LABS · RESEARCH LIBRARY</sub></p>

# NEXORA — Research References

This page collects research that helps explain the ideas behind Capability-Constructive Intelligence (CCI). These papers are useful background and important comparisons. They do **not** prove that NEXORA works.

## 1. Program synthesis and reusable methods

### DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning
**Kevin Ellis et al. (2021).** Proceedings of the 42nd ACM SIGPLAN Conference on Programming Language Design and Implementation.

- [MIT publication record and paper details](https://dspace.mit.edu/entities/publication/86d768ab-558f-4fb1-b92e-9288de643ccb)
- [ACM DOI](https://doi.org/10.1145/3453483.3454080)
- [PLDI paper page](https://pldi21.sigplan.org/details/pldi-2021-papers/55/DreamCoder-Bootstrapping-Inductive-Program-Synthesis-with-Wake-Sleep-Library-Learnin)

**Why it matters:** DreamCoder builds a library of reusable program parts from solved problems and uses the library to help solve similar problems. This is one of the closest comparisons to NEXORA's proposed capability library.

**Question for NEXORA:** What would CCI add beyond learning reusable programs and improving the search process?

## 2. Learning rules from examples

### Inductive Logic Programming at 30
**Andrew Cropper, Sebastijan Dumančić, Richard Evans, and Stephen H. Muggleton (2022).** *Machine Learning*, 111, 147–172.

- [Springer article](https://doi.org/10.1007/s10994-021-06089-1)
- [Journal of Artificial Intelligence Research introduction to ILP](https://doi.org/10.1613/jair.1.13507)

**Why it matters:** Inductive logic programming studies how a system can learn logical rules from examples and background knowledge. That is relevant to the idea of creating reusable methods instead of only saving answers.

**Question for NEXORA:** How should a capability differ from a learned logic program, and does that difference make the system more useful?

## 3. Learning how to adapt

### Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks
**Chelsea Finn, Pieter Abbeel, and Sergey Levine (2017).** Proceedings of the 34th International Conference on Machine Learning, PMLR 70, 1126–1135.

- [Proceedings of Machine Learning Research](https://proceedings.mlr.press/v70/finn17a.html)

**Why it matters:** This work studies how a model can learn across many tasks so it can adapt to a new task with fewer examples.

**Question for NEXORA:** Could a strategy selector learn which problem-solving methods work best for different task types?

## 4. Learning over time without forgetting

### Overcoming Catastrophic Forgetting in Neural Networks
**James Kirkpatrick et al. (2017).** *Proceedings of the National Academy of Sciences*, 114(13), 3521–3526.

- [PNAS open article](https://doi.org/10.1073/pnas.1611835114)
- [PubMed record](https://pubmed.ncbi.nlm.nih.gov/28292907/)

**Why it matters:** The paper studies how a neural network can learn new tasks while keeping useful performance on earlier tasks. NEXORA's capability library would face a related challenge: a new method should not break older ones.

**Question for NEXORA:** Can capability updates be accepted without causing too many regressions?

## 5. Building programs from specifications

### A Theory of Formal Synthesis via Inductive Learning
**Susmit Jha and Sanjit A. Seshia (2017; preprint 2015).** *Acta Informatica*, 54, 693–726.

- [Publisher DOI](https://doi.org/10.1007/s00236-017-0294-5)
- [arXiv preprint](https://arxiv.org/abs/1505.03953)

**Why it matters:** This research studies ways to build programs from examples and formal requirements. It also discusses counterexample-guided methods, where a failed example can help improve a candidate program.

**Question for NEXORA:** How could counterexamples help a system improve a capability without simply memorizing the failed case?

## 6. Compression and simpler explanations

### The Minimum Description Length Principle in Coding and Modeling
**Andrew R. Barron, Jorma Rissanen, and Bin Yu (1998).** *IEEE Transactions on Information Theory*, 44(6), 2743–2760.

- [IEEE publication record](https://doi.org/10.1109/18.720554)
- [Author-hosted paper PDF](https://www.stat.yale.edu/~arb4/publications_files/TheMinimumDescriptionLengthPrincipleInCodingAndModelingIEEEIT.pdf)

**Why it matters:** Minimum Description Length looks at the balance between how complicated a model is and how well it explains the data. NEXORA uses this as inspiration for finding shared patterns across methods.

**Question for NEXORA:** Can the capability library become smaller without becoming less accurate or much slower?

## 7. Checking that systems follow rules

### Model Checking, Second Edition
**Edmund M. Clarke Jr., Orna Grumberg, Daniel Kroening, Doron Peled, and Helmut Veith (2018).** The MIT Press.

- [MIT Press book page](https://mitpress.mit.edu/9780262038836/model-checking/)

**Why it matters:** Model checking is a way to check whether a system follows a formal description of how it should behave. It is a useful background source for thinking about tests and guarantees.

**Question for NEXORA:** Which capability properties can be checked with formal methods, and which can only be tested on examples?

## How these references should be used

When adding a paper to this list, include its title, authors, year, publication venue, and a stable link. Also explain what the paper actually shows and how it connects to NEXORA.

A paper should not be described as support for the whole CCI theory unless it has actually tested that theory. Some sources explain a related method; others show a problem NEXORA will need to solve.

## Prior-work reminder

The ideas of reusable procedures, rule learning, program generation, adaptation, verification, and compression already have a long research history. NEXORA should not claim that any one of these ideas is new by itself.

The important question is whether the specific CCI design can combine them in a way that produces a measurable benefit over the closest existing systems.
