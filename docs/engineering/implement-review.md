## What it does

`implement-review` compares a finished implementation with the written design it was meant to follow, and inventories the places where the two disagree. It reports three kinds of finding: an **omission** the design required and the code lacks, a **deviation** the design stated one way and the code does another, and an **addition** the design never decided and the code chose.

It is a review, not a repair. It writes the decisions back to the design doc and spec, and leaves the code alone: findings decided `update-code` stay in the review files as a rework list. It never asks `implement` or `implement-spec` to record anything, so the build flow stays exactly as it was.

Discovery walks a ledger of every design statement, every acceptance criterion and every behavioural change in the diff. A row with no verdict is reported before any finding is written, so an unchecked area cannot pass for a clean one. A statement marked implemented still has to name the contract-level choices the statement left open, and a diff hunk no statement covers becomes a design-silent finding rather than being folded into a file-level pass.

## When to reach for it

You invoke this by typing `/implement-review`, and the agent won't reach for it on its own. Reach for it after an `/implement` or `/implement-spec` run has finished, when you want to know what the build left out, did differently, or invented.

For a check of the diff against the repo's coding standards and the spec, use [code-review](https://aihero.dev/skills-code-review) instead; `implement-review` compares the build with the whole written design and asks you to decide every difference.

## Prerequisites

The feature's written design, spec and tickets must be findable, and the implementation must have a base commit to diff against. The skill looks under `.scratch/<feature>/` and asks for anything the branch does not settle. It writes one file per kind under `.scratch/<feature>/review/`.

## The three findings

| Finding | Meaning | Example |
| --- | --- | --- |
| **Omission** | The design required it, the code lacks it | The design says a failed dispatch marks the job failed; no such state exists |
| **Deviation** | The design required one thing, the code does another | The design fixes a retry limit; the code uses a different one |
| **Addition** | The design never decided, the code chose | A default timeout the design never mentioned |

Each finding is classified once, in the order omission, deviation, addition. Only contract-level differences count: observable behaviour, interfaces, data shapes, defaults, error handling, boundaries and performance limits. Private helpers, log wording and formatting stay out.

When the design doc, the spec and the tickets disagree, the review reports the stale source and classifies the code against the source that owns the point: the design doc for technical decisions, the spec for scope and acceptance, the ticket for its unit's scope. A design that contradicts itself goes to you before anything is classified.

## The decision and the write-back

Every finding gets one decision:

- `update-design` writes the code's state back into the design: the design doc for a technical decision, the spec when scope or acceptance changes.
- `update-code` leaves the finding as a rework item; the review does not touch the code.
- `defer` records why the finding waits and what would reopen it.

Decisions are taken through [grilling](https://aihero.dev/skills-grilling), in batches of at most ten findings. The whole plan is shown once and applied in one pass. A finding cannot be closed without a decision, and `applied` needs evidence.

## Common questions

**Does it change my code?** No. It edits the design and spec, and leaves `update-code` findings in the review files as a rework list.

**Does it run automatically after `/implement`?** No. It is user-invoked, and neither `implement` nor `implement-spec` knows it exists.

**Why these three names?** Drift describes a gradual separation over time; omission, deviation and addition each name a point-in-time difference and its direction.

## It's working if

- Every finding names either the design section that required it or that the design did not cover it.
- Every finding ends with a decision and, for a design update, the section that now owns the decision.
- The code diff for the review is empty: the review changed only the design, spec and review files.
- A second run verifies the applied findings rather than opening them again.

## Where it fits

It runs after [implement](https://aihero.dev/skills-implement) or [implement-spec](https://aihero.dev/skills-implement-spec) has finished. It is optional and never required before a PR. Its neighbour [code-review](https://aihero.dev/skills-code-review) reviews how the diff was built; `implement-review` reviews how the build matches the written design and records the decisions that mismatch needs. It uses [grilling](https://aihero.dev/skills-grilling) for the decision rounds.

[ask-matt](https://aihero.dev/skills-ask-matt) is the router over the whole set.
