---
name: drift-recording
description: "Discover and record drifts after an implementation run: compare a finished build with its written design and the ticket's implementation decisions, then write one file per deviation or gap for drift-review to decide. Use when the user asks to record drifts after a build, or when drift-review starts its discovery pass."
---

# Drift Recording

A **drift** is one place where a finished build departs from the written design it was meant to follow.

- A **deviation** is a departure where the design decided one thing and the code does another.
- A **gap** is a departure where the design never decided, and the code had to.

The test is surprise. A reader of the design would be surprised by what the code does.

Drift recording happens **after** implementation, during drift review. The implementation skills do not call this skill, do not create a drifts folder, and do not write drift files while building.

## Inputs

Read all of these before recording anything:

- the design: the spec, or the ticket when that is all there is;
- the ticket set, including each ticket's `Implementation decisions` section;
- the finished code, normally `git diff <base>...HEAD` plus the files the diff names;
- the tests that exercise the changed behaviour.

`Implementation decisions` is the implementer's own record of choices the design did not specify: the choice, why it was needed, and where it shows in the code. It is evidence for gap discovery, not a drift file. A ticket without that section can still produce deviations, but a silent gap is recorded only when the code and tests make the choice visible.

## Discovery

Work the design as a checklist, not as background reading.

1. List the design's normative decisions: behaviour, boundaries, ordering, failure handling, storage, interfaces.
2. For each decision, find the code and test that implement it. If the code does something different, candidate deviation.
3. Read the ticket's `Implementation decisions`. Each choice not covered by the design is a candidate gap.
4. Verify the candidate against the code. `Built` must point to code or a test, not to a commit message or a guess.
5. Drop candidates that are only naming, formatting, refactoring, or an acceptance criterion that was never implemented. A missing acceptance criterion is unfinished work, reported to the user, not recorded as a drift.
6. Drop candidates already covered by an existing drift for the same decision. Keep both files when two tickets independently hit the same decision: the ticket traceability matters more than de-duplication.
7. Write one file per remaining drift.

Do not decide whether a drift is acceptable. Record it and leave the decision to `drift-review`.

## Where the files go

One file per drift, named `<ticket>-<slug>.md`, with the ticket reference first.

- A design that is a file keeps its drifts in `drifts/` beside it.
- A design that lives on a tracker has no file to sit beside, so the drifts go under `.scratch/<feature-slug>/drifts/`, with the title kebab-cased into the slug.

Write the files in the main checkout, not in a worktree, and leave them uncommitted. They are notes to the design owner, not part of the build branch.

## The file

```markdown
# <ticket>: <Drift title>

**Kind:** deviation or gap

**Design:** the spec or ticket decision the build departs from, or "silent" when the design never decided

**Built:** what the code does instead, with the file or test that shows it

**Why:** the constraint or implementation decision that forced the departure

**Impact:** what this changes for the design, for later tickets, or for the user

**Status:** open

**Decision:** pending
```

`Built` names the evidence. "The code uses X" is not enough; point to the file or test where X is visible. For a gap, `Design` is `silent` and `Why` comes from the ticket's implementation decision or from the code and tests that expose the choice.

## Record, never decide

Every file starts at `Status: open` with `Decision: pending`. Recording does not settle the design, and it does not waive a code-review finding. `drift-review` makes the call: `accepted` when the design absorbs the drift and the design is updated to match, `rejected` when the code is reworked to match the design.

Do not edit the design while recording. Do not mark a drift accepted or rejected. Do not merge drift files.
