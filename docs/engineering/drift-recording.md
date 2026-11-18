## What it does

`drift-recording` owns the vocabulary for a build that departs from the design it was meant to follow. A **drift** is one place where the build does something the [spec](https://www.aihero.dev/ai-coding-dictionary/spec) or [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) did not: a **deviation**, where the design decided one thing and the code does another, or a **gap**, where the design never decided and the code had to. The test is surprise: if a reader of the design would be surprised by what the code does, it is a drift.

It records and never resolves. Every drift is one file, written with `Status: open` and `Decision: pending` and left for a later [drift-review](https://aihero.dev/skills-drift-review) run to decide. That separation is the point: the build keeps moving instead of stopping to relitigate each departure, and the call goes to whoever owns the spec, not to the run that found it.

## When to reach for it

Type `/drift-recording`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically when a task fits: a build departs from a written design and the departure needs recording, or another [skill](https://www.aihero.dev/ai-coding-dictionary/skill) says to record drifts. It is model-invoked, and it supplies the words and the file layout that [implement](https://aihero.dev/skills-implement) and [implement-spec](https://aihero.dev/skills-implement-spec) pull in while they build.

Reach for it when the work came from a written design and you need to settle what counts as a departure from it. Where the question is what to do with a drift once it is recorded, use [drift-review](https://aihero.dev/skills-drift-review) instead: this skill writes the record, that one makes the decision and edits the spec.

## Prerequisites

A written design to depart from: a spec or a ticket. Work that exists only in the conversation has no design to drift from, so it records none.

The design's home decides where the files go:

| The design lives... | The drifts go... |
| --- | --- |
| In a spec file | `drifts/` beside the spec |
| On the issue tracker | `.scratch/<feature-slug>/drifts/`, with its title kebab-cased into the slug |

## The two kinds

| Kind | What it means |
| --- | --- |
| **Deviation** | The spec decided one thing, and the code does another. |
| **Gap** | The spec never decided, and the code had to. |

The test for both is surprise, and it is strict. Naming a helper is not a drift. A retry cap the spec never set is. The departure has to be something a reader of the design would notice.

## One file per drift

Each drift gets its own markdown file, named `<ticket>-<slug>.md` with the ticket reference first, so parallel implementers never collide on one filename. The file records the kind, the design decision the build departs from or "silent" when the design never decided, what the code does instead, why the constraint forced it, and what it affects.

Write them in the main checkout, not in a worktree, and leave them uncommitted. They are notes to the spec's owner, not part of the build's branch. A ticket that kept to its spec writes no file, and that is a fair result.

## Record, never resolve

Every drift starts at `Status: open` with `Decision: pending`. The recorder does not choose the ending: the review marks a drift `accepted` when the design absorbs the departure and the spec is updated to match, or `rejected` when the code is reworked to match the design, with the call and its reason in `Decision`.

Because the departure belongs to the spec, a [code-review](https://aihero.dev/skills-code-review) finding that a drift already records is that drift, not a defect for the build to undo.

## Common questions

**Is a drift just a bug or a TODO?**

No. A bug is behaviour that does not work, and it may have nothing to do with the spec. A drift is narrower: a departure from a written design, recorded whether or not anyone would call the new behaviour wrong. A TODO is future work. Recording a drift resolves nothing; it hands the decision to the spec's owner, who can absorb the departure or send it back as rework.

**Why don't the drift files join the commit?**

Because they are notes to the spec, not work on the build. The run leaves them uncommitted in the main checkout so the branch carries only the code, and the accepted decisions land in the spec at [drift-review](https://aihero.dev/skills-drift-review), not in the diff. If you expected them in the commit, you are looking at the wrong artifact: the spec is the durable one, and a drift file is only the note that it moved.

## It's working if

- A departure produces one file in the drifts folder, named after its ticket, recording the kind, the design decision or its silence, what the build does, why, and what it affects.
- Every new drift file reads `Status: open` and `Decision: pending`, with no verdict written during the build.
- The drift files sit in the main checkout and never appear in the commit.
- A ticket that kept to its spec produced no drift file.

## Where it fits

`drift-recording` is a **vocabulary layer** underneath the build skills, not a step in the chain. [implement](https://aihero.dev/skills-implement) pulls it in on every run that came from a written spec or ticket. [implement-spec](https://aihero.dev/skills-implement-spec) pulls it in at the start and again inside each implementer, and its orchestrator resolves the drifts folder from it and passes the absolute path down. Its sibling is [drift-review](https://aihero.dev/skills-drift-review), which decides the drifts it records: the recorder writes the file, the review makes the call, and neither takes the other's job. [ask-matt](https://aihero.dev/skills-ask-matt) is the router over the whole set when you are not sure which flow you are in.
