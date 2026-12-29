# 09 — Limits and Open Questions

A good research idea needs to explain what it cannot do yet. NEXORA has several major questions to answer.

## Can it build something truly useful?

A system might create a method that works on the examples it was given but fails on new ones. That would be memorization, not strong evidence that it learned a useful general method.

The main test is whether the capability works on new tasks that share the same underlying pattern.

## How does it search for a method?

There may be an enormous number of possible methods. Searching all of them would take too much time.

NEXORA needs a way to limit the search while still finding useful procedures. This is one of the biggest design challenges.

## How does it know when a method is wrong?

Some tasks have clear answers and can be checked exactly. Other tasks are uncertain or do not have one simple correct answer.

The system needs to show which parts have been proven, which have been tested, and which are still uncertain.

## Can the library become too large?

If the system keeps every method it has ever created, the library could become difficult to manage.

It may need to combine similar methods, remove outdated ones, and track which other methods depend on them. Removing a method should not break something else.

## Can learning cause forgetting?

A new capability might cause older methods to fail. The system needs tests that check existing skills after every important update.

## Can it work locally?

Running learning, search, storage, and verification on a personal computer may limit how much the system can do. The project needs real measurements, not assumptions based on a target installation size.

## What could show that the idea is wrong?

The theory would need to change if experiments show that:
- Reusing capabilities does not improve results.
- Strategy selection is no better than always using the same method.
- New capabilities do not work on held-out tasks.
- Combining methods does not help solve new problems.
- Verification takes too much time or computing power.
- Compression makes the system less accurate or much slower.
- The method only works when the answer or procedure was already supplied.

These are not small details. They are central to deciding whether the idea is worth pursuing.

**Next chapter:** [Glossary](10-glossary.md)
