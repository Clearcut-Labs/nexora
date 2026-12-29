# NEXORA Research References

This bibliography is a starting point for understanding the research areas that overlap with Capability-Constructive Intelligence (CCI). These sources are not evidence that NEXORA itself works. They establish prior work, useful methods, and important comparisons.

When citing a source in NEXORA documents, describe what it actually demonstrates. Do not imply that a paper validates the complete CCI proposal.

## 1. Program synthesis and reusable abstractions

### 1.1 DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning

**Kevin Ellis, Catherine Wong, Maxwell Nye, Mathias Sablé-Meyer, Lucas Morales, Luke Hewitt, Luc Cary, Armando Solar-Lezama, and Joshua B. Tenenbaum (2021).** Proceedings of the 42nd ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI '21).

- Paper: https://doi.org/10.1145/3453483.3454080
- Open PDF: https://people.csail.mit.edu/asolar/papers/EllisWNSMHCST21.pdf

**Why it matters:** DreamCoder learns a library of reusable program components from solved synthesis tasks and uses that library to help solve later tasks. This is one of the most important comparisons for NEXORA's proposed capability library and abstraction-learning loop.

**Question for NEXORA:** What does CCI add beyond learned program libraries, wake-sleep abstraction learning, and learned search guidance?

### 1.2 Algorithms for Learning to Induce Programs

**Kevin Ellis (2020).** PhD thesis, Massachusetts Institute of Technology.

- MIT repository record: https://dspace.mit.edu/entities/publication/2333caad-db1b-4516-8080-94bf5bb7b9ff

**Why it matters:** Examines algorithms for inducing programs, including the challenges of search over large program spaces and the role of learned inductive biases.

**Question for NEXORA:** How should a capability constructor restrict its search space while still discovering useful procedures?

### 1.3 Neurosymbolic Program Synthesis

**Swarat Chaudhuri (2025).** Survey chapter on neurosymbolic program synthesis.

- Survey PDF: https://www.cs.utexas.edu/~swarat/pubs/ns-handbook-2025.pdf

**Why it matters:** Surveys the intersection of neural learning and symbolic program synthesis, including how programs can be learned while satisfying constraints.

**Question for NEXORA:** Which components should be symbolic, learned, or hybrid, and how can the boundaries be evaluated?

## 2. Inductive logic programming

### 2.1 Inductive Logic Programming at 30

**Andrew Cropper, Sebastijan Dumančić, Richard Evans, and Stephen H. Muggleton (2022).** *Machine Learning*, 111, 147–172.

- Paper: https://doi.org/10.1007/s10994-021-06089-1
- Open article: https://link.springer.com/article/10.1007/s10994-021-06089-1

**Why it matters:** Reviews the field of learning logical programs from examples and background knowledge, including predicate invention, recursive program learning, and meta-level search.

**Question for NEXORA:** How does a capability differ from a learned logic program, and when is that distinction useful?

### 2.2 Learning Logic Programs by Combining Programs

**Andrew Cropper and Céline Hocquette (2022).**

- arXiv: https://arxiv.org/abs/2206.01614

**Why it matters:** Studies learning larger logic programs by combining smaller programs. This is relevant to capability composition and the possibility of building complex procedures from reusable parts.

## 3. Meta-learning and adaptation

### 3.1 Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks

**Chelsea Finn, Pieter Abbeel, and Sergey Levine (2017).** Proceedings of the 34th International Conference on Machine Learning, PMLR 70, 1126–1135.

- Paper: https://proceedings.mlr.press/v70/finn17a.html
- PDF: https://proceedings.mlr.press/v70/finn17a/finn17a.pdf

**Why it matters:** Introduces a method for training models so they can adapt quickly to new tasks using a small number of examples and gradient updates.

**Question for NEXORA:** Can strategy selection or capability construction learn to adapt across task families, and how should that be compared with established meta-learning?

## 4. Continual learning and forgetting

### 4.1 Overcoming Catastrophic Forgetting in Neural Networks

**James Kirkpatrick et al. (2017).** *Proceedings of the National Academy of Sciences*, 114(13), 3521–3526.

- Paper: https://doi.org/10.1073/pnas.1611835114
- Open article: https://pmc.ncbi.nlm.nih.gov/articles/PMC5380101/

**Why it matters:** Studies catastrophic forgetting in neural networks and introduces elastic weight consolidation. NEXORA's capability library is a different proposed representation, but it still faces the broader problem of retaining old competence while learning new things.

**Question for NEXORA:** Can a growing capability library avoid regressions, conflicting rules, and uncontrolled accumulation?

## 5. Formal synthesis and verification

### 5.1 A Theory of Formal Synthesis via Inductive Learning

**Susmit Jha and Sanjit A. Seshia (2015).**

- arXiv: https://arxiv.org/abs/1505.03953

**Why it matters:** Develops a theoretical framework for formal inductive synthesis and discusses oracle-guided and counterexample-guided approaches.

**Question for NEXORA:** How can counterexamples guide capability revision without allowing a candidate to overfit the examples used to generate it?

### 5.2 An Inductive Synthesis Framework for Verifiable Reinforcement Learning

**He Zhu, Zikang Xiong, Stephen Magill, and Suresh Jagannathan (2019).**

- arXiv: https://arxiv.org/abs/1907.07273

**Why it matters:** Explores how formal verification and synthesis can help enforce properties in learning-enabled systems.

**Question for NEXORA:** Which capability properties can be proven, which can only be tested empirically, and how should uncertainty be reported?

## 6. Compression and model selection

### 6.1 Modeling by Shortest Data Description

**Jorma Rissanen (1978).** *Automatica*, 14(5), 465–471.

- Paper: https://doi.org/10.1016/0005-1098(78)90005-5
- IBM publication record: https://research.ibm.com/publications/modeling-by-shortest-data-description

**Why it matters:** Foundational work on choosing models using description length. It motivates the idea that a compact representation should account for both the model and the data it explains.

### 6.2 The Minimum Description Length Principle in Coding and Modeling

**Andrew R. Barron, Jorma Rissanen, and Bin Yu (1998).** *IEEE Transactions on Information Theory*, 44(6).

- PDF: https://www.stat.yale.edu/~arb4/publications_files/TheMinimumDescriptionLengthPrincipleInCodingAndModelingIEEEIT.pdf

**Why it matters:** Reviews MDL as a principle for data compression and statistical model selection.

**Question for NEXORA:** Does a capability abstraction genuinely shorten the total description of a library while preserving predictive behavior, or does it merely move complexity into the search and runtime?

## 7. How to use this bibliography

For each new paper added to this list, record:

- Full title, authors, year, and venue.
- DOI or stable publisher/university/arXiv URL.
- The paper's actual contribution.
- The part of NEXORA it informs.
- The closest similarity to the CCI proposal.
- A concrete difference that remains to be tested.
- Any limitations or contradictory findings.

Prefer peer-reviewed conference and journal papers, university repositories, and original author publications. Preprints can be useful, but label them as preprints. A citation is a route to evidence, not a substitute for reading it.

## 8. Important prior-art note

Several ingredients proposed for CCI already exist in established research. DreamCoder, in particular, already combines program synthesis with the discovery and reuse of abstractions. Inductive logic programming learns rules from examples; meta-learning studies adaptation across tasks; MDL studies compact explanatory models; and formal synthesis uses specifications and counterexamples to guide candidate construction.

Therefore, NEXORA should not claim that reusable procedures, self-improvement, abstraction learning, or verification are individually new. The research challenge is to define a precise architecture and show, through controlled experiments, whether its particular combination provides a measurable advantage over the closest existing systems.
