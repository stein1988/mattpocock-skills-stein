## What it does

`drift-review` runs after `/implement` or `/implement-spec` has finished. It compares the finished build with the written design it was meant to follow, records every genuine **drift**, grills the decisions with you, and folds the accepted ones back into the design.

A **drift** is one place where the build departs from the design: a **deviation**, where the design decided one thing and the code does another, or a **gap**, where the design never decided and the code had to. The vocabulary and file format belong to [drift-recording](https://aihero.dev/skills-drift-recording). This skill runs the discovery pass, then makes the decisions.

Discovery reads the spec, the tickets, each ticket's **Implementation decisions** section, and the diff from the base commit. It writes one drift file per departure, verifies each `Built` against the code, and drops stale or unfinished-work candidates. Decisions are reviewed in batches of at most 10. Every file stays separate, even when several tickets hit the same decision; grouping is only for the review conversation.

## When to reach for it

You invoke this by typing `/drift-review`, after implementation is complete. The implementation skills do not call it and do not create drift files while building.

| Your situation | Reach for |
| --- | --- |
| A finished `/implement` or `/implement-spec` run and a branch to check | `/drift-review`, with the spec and branch |
| An existing `drifts/` folder from an earlier review | `/drift-review` with that folder |
| The build is still running | Finish the build first; this skill reviews finished work |
| A missing acceptance criterion, not a design departure | Report incomplete work; do not record a drift |

## Common questions

**Why doesn't implementation record drifts while it builds?**

Because recording during the build gives the implementation agent a way to defer acceptance criteria. The review agent has the complete diff and the least context pressure, so it can compare design and code without steering the build. The implementation skills stay focused on finishing the tickets.

**How does it find gaps when the design never decided?**

Each ticket carries an `Implementation decisions` section. The implementer records choices the design did not specify, with the reason and the code location. Discovery uses those notes as evidence, then verifies the choice in the code. A gap with no note and no visible code evidence is not recorded.

**What happens to a missing acceptance criterion?**

It is not a drift. It is unfinished work against its ticket. `drift-review` reports it and leaves it for the build to finish; recording it as a gap would hide the missing work.

**Does it fix rejected drifts?**

No. It records the decision and hands the rejected ones back as rework. The code change happens in a later implementation pass.

## It's working if

- Discovery writes drift files before any decision is discussed.
- Every `Built` field points to code or a test, not to a commit message or a guess.
- The user reviews at most 10 drifts per batch.
- Accepted decisions appear in the design, and rejected ones are listed as rework.
- No drift file stands in for an implementation decision that the ticket already records, and no missing acceptance criterion is treated as a drift.
