---
name: drift-review
description: "Find, decide and fold drifts after implementation: discover departures from the design, grill each open drift in batches, then apply the accepted decisions to the spec."
disable-model-invocation: true
---

Find, decide and fold the **drifts** left by a finished implementation.

A drift is a departure from the written design: a **deviation**, where the design decided one thing and the code does another, or a **gap**, where the design never decided and the code had to. `drift-recording` owns the definition and the file format.

This skill runs **after** `/implement` or `/implement-spec` has finished. The implementation skills do not record drifts and do not know this skill exists.

## Steps

1. Read the design, the tickets, and the ticket `Implementation decisions` sections. Resolve the branch and base commit, then inspect `git diff <base>...HEAD`.

2. Find existing drift files. If there are none, or if the user asks for a fresh pass, call the Skill tool with `drift-recording` to run discovery over the design, tickets, decisions, and diff. Pass the absolute drifts folder. Discovery writes the files; it does not decide them.

3. If discovery returns no drifts, report that and stop.

4. Verify every open drift against the current code. A drift whose `Built` no longer matches the code is stale: report it to the user rather than grilling it as a live decision.

5. Group the remaining drifts by **decision point**: the same design section, the same code mechanism, and the same design edit. Grouping is for review only. Keep every file separate.

6. Grill the groups in batches of at most 10. For each group, put the evidence to the user: what the design decided or that it was silent, what the code does, why, and what changes if the decision is accepted. Recommend `accepted` or `rejected`. For `accepted`, name the design edit it makes.

7. Confirm the whole plan as one list: each accepted edit, each rejected rework, and any deferred drift. Wait for the user to confirm.

8. Apply in one pass:
   - fold each accepted decision into the design where it lives, editing the section that owns the decision;
   - set each decided drift's `Status` to `accepted` or `rejected` and write the call and its reason into `Decision`;
   - leave a deferred drift at `Status: open`.

9. Report the accepted drifts and the design sections they changed, the rejected drifts as rework, and any deferred ones. Leave the code rebuild to the user.

## Missing acceptance criteria

A missing acceptance criterion is not a drift. If the code review or the discovery pass finds required behaviour that was never built, report it as incomplete work against its ticket. Do not record it as a gap and do not grill it as a design decision.
