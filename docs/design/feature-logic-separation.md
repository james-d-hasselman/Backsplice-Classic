# Separate Feature Logic from Forms

- **Status:** draft
- **Date:** 2026-12-16
- **Related ADR:** ADR-0003: Separate Feature Logic from Forms

<!--
Proposes one change; it is scaffolding for the change, not a description of the
system. Aim for 1-3 pages. A fix uses sections 3 and 8 heavily; a new feature
uses them lightly. A small, reversible change needs only sections 1, 4, 5 and 8.
A change inside one module can be a PR description instead.
-->

## 1. Problem

<!-- 2-3 sentences. Who needs what and why now, or which flaw this fixes and
which goal or constraint it violates. Copy the evidence from the assessment. -->

The user interface and feature logic are tightly coupled
[TD4](../architecture.md#112-technical-debt) which makes it difficult to write
automated tests [TD2](../architecture.md#112-technical-debt). Backsplice
violates quality goals "Every features is covered by automated tests..." and
"The user interface is easy to swap out for a new one."
[1.1](../architecture.md#11-quality-goals)

## 2. Goals and non-goals

<!-- Goals: testable statements of what must be true afterward.
Non-goals: related problems deliberately left alone. -->

- Goals:
    - An end-to-end automated test can be written for the create paperwork
      feature without referencing the `System.Windows.Forms` assembly.
      [TD4](../architecture.md#112-technical-debt)
- Non-goals:
    - Making all features read settings the same way and at the same point in
      their lifecycle. [8.7](../architecture.md#87-configuration)
      [TD7](../architecture.md#112-technical-debt)

## 3. Current behavior (baseline)

<!-- What the system does today in the affected area, including quirks users
may rely on. Link the characterization tests that pin this down. -->

Every form and dialog contains the logic for its related feature
[TD4](../architecture.md#112-technical-debt). Backsplice has settings that
control the behavior of each feature. Most features read the settings from
static properties on the BackspliceMain Form (Backsplice's main window).
AddScout reads settings directly from the .NET application settings.
[8.7](../architecture.md#87-configuration)
[TD7](../architecture.md#112-technical-debt) Backsplice reads the settings into
memory at startup. Settings are never refreshed from disk after startup and
Backsplice does not include any code to handle that scenario. This can be
confirmed by reading the code.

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