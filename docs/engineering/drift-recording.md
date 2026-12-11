## What it does

`drift-recording` owns the vocabulary and the discovery procedure for a build that departs from its written design. A **drift** is one place where the finished code does something the design did not: a **deviation**, where the design decided one thing and the code does another, or a **gap**, where the design never decided and the code had to. The test is surprise: a reader of the design would be surprised by what the code does.

The skill runs **after** implementation, from [drift-review](https://aihero.dev/skills-drift-review). The implementation skills do not call it, do not create a `drifts/` folder, and do not write drift files while building.

It records and never resolves. Each drift is one file, starting at `Status: open` with `Decision: pending`, left for `drift-review` to decide. Recording a drift does not waive a code-review finding and does not stand in for an unfinished acceptance criterion.

## When to reach for it

The agent reaches for it during a `drift-review` discovery pass, or when you ask it to record drifts after a build. It is not a build-time skill.

Reach for it when you have a written design, a finished diff, and tickets whose `Implementation decisions` sections record choices the design did not specify. If the work exists only in the conversation, there is no written design to depart from.

## The two kinds

| Kind | What it means |
| --- | --- |
| **Deviation** | The design decided one thing, and the code does another. |
| **Gap** | The design never decided, and the code had to. |

The test for both is surprise, and it is strict. Naming a helper is not a drift. A retry cap the design never set is.

## One file per drift

Each drift gets its own markdown file, named `<ticket>-<slug>.md` with the ticket reference first. The file records the kind, the design decision the build departs from or `silent`, what the code does instead with the file or test that shows it, why the constraint forced it, and what it affects.

Write the files in the main checkout, not in a worktree, and leave them uncommitted. A ticket that kept to its design writes no file, and that is a fair result. Two tickets that hit the same decision keep two files; do not merge them.

## Common questions

**Why record after implementation instead of during it?**

Because recording during the build gives the implementation agent an escape hatch from acceptance criteria. The review pass has the full diff and no incentive to defer work, so it can separate a genuine design departure from an unfinished ticket.

**Where do the files go?**

A design that is a file keeps its drifts in `drifts/` beside it. A design that lives on a tracker has no file to sit beside, so the files go under `.scratch/<feature-slug>/drifts/`, with the title kebab-cased into the slug.

**What if the design never decided and the ticket has no implementation decisions?**

A silent gap without a ticket note is recorded only when the code and tests make the choice visible. Otherwise it is not recorded; the evidence is too weak to call it a departure.

**Is a drift a bug or a TODO?**

No. A bug is behaviour that does not work. A TODO is future work. A drift is narrower: a departure from a written design, recorded so the design owner can accept or reject it.

## It's working if

- Every drift file is one deviation or gap, named after its ticket, with `Built` pointing to code or a test.
- No drift file is written during implementation.
- A missing acceptance criterion is reported as unfinished work, not recorded as a drift.
- Drift files stay uncommitted and separate, even when several tickets share a decision.
