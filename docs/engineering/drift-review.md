## What it does

`drift-review` decides the **drifts** an [implement](https://aihero.dev/skills-implement) or [implement-spec](https://aihero.dev/skills-implement-spec) run leaves beside the design it departed from: the [spec](https://www.aihero.dev/ai-coding-dictionary/spec), or the [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) when that is all there is. Each drift is a departure the build made from the design: a **deviation**, where the design decided one thing and the code does another, or a **gap**, where the design never decided and the code had to. It interviews you to a decision on each one, then folds the accepted drifts back into the design and marks the rejected ones as rework.

It writes nothing until the whole review is decided: the decisions are coupled, and the design is one document, so the run absorbs them in a single pass rather than an edit per drift. It also never rebuilds the code. Deciding and reworking are separate jobs.

## When to reach for it

You invoke this by typing `/drift-review`, and the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own. Reach for it after an [implement](https://aihero.dev/skills-implement) or [implement-spec](https://aihero.dev/skills-implement-spec) run leaves `Status: open` drifts beside the design, since those are what `/drift-review` reads.

| Your situation | Reach for |
| --- | --- |
| An `/implement` or `/implement-spec` run left undecided drifts beside the design | `/drift-review` |
| The design itself is still unsettled, before any build | [grill-with-docs](https://aihero.dev/skills-grill-with-docs), then [to-spec](https://aihero.dev/skills-to-spec) |
| You want the build's lessons for the agent's environment, not its drift decisions | [retro](https://aihero.dev/skills-retro) |

## Prerequisites

- The design the drifts sit beside: a spec, or the ticket when that is all there is. The drifts sit in a `drifts/` folder beside a design file, or under `.scratch/<feature-slug>/drifts/` when the design lives on a tracker.
- The issue tracker configured by [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills), which `/drift-review` reads when the design, or its updates, live on the tracker.

## The review is an interview

The drifts arrive as numbered questions in **rounds**, the way [grilling](https://aihero.dev/skills-grilling) runs an interview: a round asks the decisions that do not depend on another open answer, and each question carries its drift's evidence plus a recommended call. A drift whose decision depends on another open drift waits for a later round.

Finding the evidence is the agent's job and the accept-or-reject calls are yours. Before a drift reaches you it is checked against the build, so the question describes what the code actually does now, not only what the drift claimed when it was written.

## One pass, after the confirmation

Every drift stays `Status: open` until you confirm the whole plan, so a stopped [session](https://www.aihero.dev/ai-coding-dictionary/session) leaves the design untouched and nothing half-applied. The confirmation shows what the pass will do: each accepted drift with the design edit it makes, each rejected drift on the rework list, and any drift you chose to defer.

Then the writes land together. Accepted decisions become one coherent edit to the design, in the section that owns each decision. Rejected drifts stay in place as the rework record. The code is not touched: a rejected drift is the next run's work, not this one's.

## Common questions

**Why not apply each drift as we decide it?**

Because the decisions are coupled and the design is one document. Accepting one drift changes the design the next drift hangs off, so an edit per drift would have the design absorbing decisions that later answers can still revise. One pass also lets related drifts land as one paragraph instead of three edits that argue with each other. It is the same gate `grilling` ends on: act only once the understanding is shared.

**What happens to a rejected drift?**

It becomes rework. Its file ends at `Status: rejected` with the call in `Decision`, and it appears on the rework list with what needs to change. The code is not rebuilt here, so a rejected drift is handed on to [implement](https://aihero.dev/skills-implement), or to a ticket on the tracker.

**A drift no longer matches the code. Which status does it get?**

The review puts that finding to you with the drift. Rejecting is the usual call, since the drift does not stand and there is nothing to rework; `Decision` records that the build or the design already moved. Accepting also works when the earlier departure is still the design you want.

**Can I decide only some of the drifts today?**

Yes. A deferred drift stays `Status: open`, so a later run picks it up, and the report names it. Nothing is written for a deferred drift.

**Is a tracker spec updated in place?**

Yes, whenever the tracker can amend the body. A design that is a file is edited in place; one that lives as a tracker issue is amended through the tracker's operations, or with a comment on the issue when the tracker has no way to amend the body. The drift files themselves change on disk either way.

## It's working if

- The drifts arrive as numbered rounds with a recommendation each, not one message asking you to approve everything.
- Nothing is written to the design or the drift files until you confirm the plan.
- An accepted drift changes the design section its decision belongs to, in words that read as if the design had always said it.
- A rejected drift ends at `Status: rejected` with the call in `Decision`, and appears on the rework list.
- A second run finds deferred drifts still `open` and the decided ones untouched.

## Where it fits

`drift-review` is the close-out of the build step of the main chain. The build records the drifts on either path, a ticket at a time or a whole spec in one run, and `/drift-review` decides them before the work moves on to retro:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → drift-review → retro
```

Its neighbours are [implement](https://aihero.dev/skills-implement) and [implement-spec](https://aihero.dev/skills-implement-spec), which write the drifts it reads, and [grilling](https://aihero.dev/skills-grilling), the interview it runs to reach the decisions. The record format itself belongs to [drift-recording](https://aihero.dev/skills-drift-recording): this skill decides the drifts, it does not record them. [ask-matt](https://aihero.dev/skills-ask-matt) is the router over the whole set when you are not sure which flow you are in.
