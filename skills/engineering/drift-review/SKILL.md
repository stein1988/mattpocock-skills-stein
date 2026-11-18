---
name: drift-review
description: "Decide the drifts an /implement or /implement-spec run left beside its spec or ticket, then fold the accepted ones back into the design."
disable-model-invocation: true
---

Call the Skill tool with "grilling".

A **drift** is a departure from the design recorded during an `/implement` or `/implement-spec` run: one file per departure, named after the ticket that produced it, either a **deviation**, where the design decided one thing and the code does another, or a **gap**, where the design never decided and the code had to. This skill decides each open drift with the user, then writes the decision back. An **accepted** drift folds into the design. A **rejected** drift goes back to the code.

The **design** is the written thing the drifts sit beside: the spec, or the ticket when that is all there is.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Steps

1. Find the drifts. The user normally passes a spec, a ticket, a drift file, a drifts folder, or nothing. With nothing, look for `drifts/` folders in the repo and ask which to review when there is more than one. Read every drift whose `Status` is `open`, plus any decided drift the user names. When none are in scope, say so and stop.

2. Read and verify. Read the design the drifts sit beside, and any ticket a drift came from. Verify each drift against the build: read the code it describes and check that `Built` is still true. A drift the build no longer matches is stale, so put that finding to the user with it.

3. Grill the decisions, one round at a time, in the format `grilling` gives you. Each drift is a question, unless several turn on the same decision, in which case one question covers them. A drift whose decision depends on another open drift belongs to a later round. Each question carries the drift's evidence: what the design decided or that it was silent, what the build does, why, and what it affects. Recommend `accepted` or `rejected`; for `accepted`, name the design edit it makes.

4. Confirm the plan. When every open drift is decided or explicitly deferred, show the whole plan as one list: each accepted edit, each rejected rework, and each deferred drift. Wait for the user to confirm the shared understanding.

5. Apply in one pass. Nothing is written before this point: the decisions are coupled, so the design absorbs them as one coherent edit. Then:
   - fold each accepted decision into the design where it lives. A design that is a file is edited in place; one that lives on a tracker is amended through the tracker doc's operations, or with a comment when the tracker cannot amend it itself. Edit the section that owns the decision: Implementation Decisions for technical behaviour, User Stories for user-visible behaviour, Testing Decisions for seams. When the design is a ticket, fold into the part of the ticket that owns the decision instead: What to build for behaviour, Acceptance criteria for the observable bar. A deviation rewrites the decision it contradicts; a gap adds the decision the design was missing. Where several accepted drifts land in one section, make one edit that reads as if the design had always said it. Keep the design document's rule: no file paths, no code snippets.
   - set each decided drift's `Status` to `accepted` or `rejected`, and write the call and its reason into `Decision`. Leave a deferred drift at `Status: open`.

6. Report. Name the accepted drifts and the design sections they changed, list the rejected drifts as rework, and name any deferred ones. Leave the rebuild to the user: this skill decides, it does not rework the code.
