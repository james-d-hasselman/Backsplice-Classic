# <Feature or fix name>

- **Status:** draft / accepted / implemented / abandoned
- **Date:** YYYY-MM-DD
- **Fixes:** <!-- link to the assessment row (fixes only) -->
- **Related ADR:** <!-- link, if one is written -->

<!--
Proposes one change; it is scaffolding for the change, not a description of the
system. Aim for 1-3 pages. A fix uses sections 3 and 8 heavily; a new feature
uses them lightly. A small, reversible change needs only sections 1, 4, 5 and 8.
A change inside one module can be a PR description instead.
-->

## 1. Problem

<!-- 2-3 sentences. Who needs what and why now, or which flaw this fixes and
which goal or constraint it violates. Copy the evidence from the assessment. -->

## 2. Goals and non-goals

<!-- Goals: testable statements of what must be true afterward.
Non-goals: related problems deliberately left alone. -->

- Goals:
- Non-goals:

## 3. Current behavior (baseline)

<!-- What the system does today in the affected area, including quirks users
may rely on. Link the characterization tests that pin this down. -->

## 4. Options considered

<!-- Always include "do nothing" and "smallest possible fix". Each option must
differ in a boundary, a dependency or a data flow, not just in naming. Spike
the riskiest assumption before sketching. Sketch every option at the same
level, compare in words, and keep the rejected sketches. -->

| Option | How it works | Meets goals? | Cost and risk |
| --- | --- | --- | --- |
| Do nothing |  |  |  |
| Smallest fix |  |  |  |

### Option A: Do nothing

<!-- Sketch: what stays as is and what that costs over time. -->

<!-- Explanation: why this is or is not acceptable. Which goals it fails. -->

### Option B: Smallest fix

<!-- Sketch: a diagram or short outline of the change, at the same level of
detail as the other options (title, scope, key, labeled arrows). -->

<!-- Explanation: what it changes, what it leaves alone, and why it is or is
not enough. Link any spike results. -->

### Option C: <name>

<!-- Copy this subsection for each further option. -->

## 5. Proposed design

<!-- Components and interfaces that change, and what stays the same.
Data model, file format and migration changes.
Diagram of the affected part: title, scope, key, labeled arrows. -->

## 6. Failure and edge cases

<!-- Bad or huge input, concurrency, a dependency down or slow, failure
halfway, permissions, behavior differences from the old version, how it is
displayed. -->

## 7. Migration and rollback

<!-- Steps: ordered, each small enough to ship on its own, riskiest first.
Rollback: how to undo it, including anything that cannot simply be undone.
Compatibility: what happens to existing user data and files. -->

## 8. Testing and verification

<!-- Before: characterization tests of current behavior.
After: tests of new behavior.
Re-check: the walk-through or scenario that exposed the problem, and the
expected result now. -->

## 9. Impact on other documents

<!-- Overview sections to update, assessment rows to close, ADR to add. -->

## 10. Open questions

- [ ]

## 11. Decision log

- YYYY-MM-DD: <change to the design> because <reason>

## 12. Retrospective

<!-- Fill in after shipping, a few weeks out. See retrospective.md. -->