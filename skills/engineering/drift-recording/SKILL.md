---
name: drift-recording
description: What a drift is and how to record one beside the spec. Use when a build departs from the design it follows, deciding something the design never decided or contradicting what it did, or when another skill tells you to record drifts.
---

# Drift Recording

A **drift** is one place where a build departs from the design it was meant to follow. There are two kinds:

- **Deviation**: the spec decided one thing and the code does another.
- **Gap**: the spec never decided and the code had to.

The test is surprise. If a reader of the spec would be surprised by what the code does, it is a drift. Naming a helper is not a drift. A retry cap the spec never set is.

A drift needs a written design to depart from, a spec or a ticket. Work that exists only in the conversation has no design to drift from, so it records none.

## Record, never resolve

Recording and deciding are separate jobs. The build keeps moving, and every drift it records starts at `Status: open` with `Decision: pending`. A later review pass decides it: `accepted` when the design absorbs the drift and the spec is updated to match, `rejected` when the code is reworked to match the spec, with the call and its reason in `Decision`.

The recorder never makes that call. A recorded departure belongs to the spec, not to the build, so a code review finding that a drift already records is that drift, not a defect to fix.

## Where the files go

One file per drift, in the `drifts/` folder beside the design it departs from: the spec when the work came from one, and the ticket when that is all there is.

- a design that is a file keeps its drifts in `drifts/` next to it;
- a design that lives on a tracker has no file to sit beside, so the drifts go under `.scratch/<feature-slug>/drifts/`, with its title kebab-cased into the slug.

Name each file `<ticket>-<slug>.md`, the ticket reference first, so parallel implementers never collide on a filename. A ticket that kept to its spec writes no file, and that is a fair result.

Drifts are notes to whoever owns the design. Write them in the main checkout, not in a worktree, and leave them uncommitted: they do not join the build's branch.

## The file

<drift-template>

# <ticket>: <Drift title>

**Kind:** deviation or gap

**Design:** the spec or ticket decision the build departs from, or "silent" when the spec never decided

**Built:** what the code does instead

**Why:** the constraint that forced the departure, or why the gap had to be filled

**Impact:** what this changes for the spec, for later tickets, or for the user

**Status:** open

**Decision:** pending

</drift-template>

The user runs `/drift-review` to decide the open ones, and folds the accepted decisions back into the design.
