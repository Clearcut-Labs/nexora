# 07 — How to Test the Theory

The best way to find out whether CCI is useful is to build a small experiment and compare it with other methods.

The first version should not try to be a general assistant. It should focus on one small group of tasks where the answers can be checked.

## A possible first experiment

Imagine a system that needs to solve a family of simple symbolic problems.

1. Give it a small set of basic operations.
2. Show it some training examples.
3. Let it try to build a reusable method.
4. Test the method on examples it has never seen.
5. Give it a second method and see whether it can combine them.
6. Check whether the combined method works on a new problem.
7. Compare it with a system that uses fixed methods.
8. Repeat the experiment and record the results.

This could show whether the system is learning a reusable procedure or just memorizing examples.

## What should be measured?

| Measurement | Why it matters |
| --- | --- |
| Accuracy | How often does it get the task right? |
| Held-out performance | Does the method work on new examples? |
| Reuse | How often does it use an existing capability successfully? |
| Transfer | Can a method help with a related task? |
| Search time | How long does it take to find or build a method? |
| Verification time | How much effort is needed to test it? |
| Storage | How much disk space does the library use? |
| Memory | How much RAM does the system need? |
| Regressions | Does a new method break something that worked before? |

## Compare it fairly

NEXORA should be compared with relevant existing approaches, such as:
- A fixed set of hand-written rules.
- A conventional program-synthesis system.
- A system that uses the same methods but does not learn reusable capabilities.
- Other related approaches where a fair comparison is possible.

The systems should use the same task definitions and test examples. The report should explain the hardware, software, and resource limits.

## Keep test examples separate

The system should not use the final test examples when creating its methods. Otherwise, it may simply memorize the answers.

Training examples help it build a method. Validation examples help choose between candidate methods. Test examples are saved until the final evaluation.

## Report failures too

If the method fails, that should be recorded. A useful research project should report what did not work, not only the most impressive result.

**Next chapter:** [Research that came before](08-research-that-came-before.md)
