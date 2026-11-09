---
name: drift-review
description: "Decide the drifts an /implement-spec run left beside the spec, then fold the accepted ones back into it."
disable-model-invocation: true
---

Call the Skill tool with "grilling".

A **drift** is a departure from the spec recorded during an `/implement-spec` run: one file per departure, named after the ticket that produced it, either a **deviation**, where the spec decided one thing and the code does another, or a **gap**, where the spec never decided and the code had to. This skill decides each open drift with the user, then writes the decision back. An **accepted** drift folds into the spec. A **rejected** drift goes back to the code.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Steps

1. Find the drifts. The user normally passes a spec, a drift file, a drifts folder, or nothing. With nothing, look for `drifts/` folders in the repo and ask which to review when there is more than one. Read every drift whose `Status` is `open`, plus any decided drift the user names. When none are in scope, say so and stop.

2. Read and verify. Read the spec the drifts sit beside, and any ticket a drift came from. Verify each drift against the build: read the code it describes and check that `Built` is still true. A drift the build no longer matches is stale, so put that finding to the user with it.

3. Grill the decisions, one round at a time, in the format `grilling` gives you. Each drift is a question, unless several turn on the same decision, in which case one question covers them. A drift whose decision depends on another open drift belongs to a later round. Each question carries the drift's evidence: what the spec decided or that it was silent, what the build does, why, and what it affects. Recommend `accepted` or `rejected`; for `accepted`, name the spec edit it makes.

4. Confirm the plan. When every open drift is decided or explicitly deferred, show the whole plan as one list: each accepted edit, each rejected rework, and each deferred drift. Wait for the user to confirm the shared understanding.

5. Apply in one pass. Nothing is written before this point: the decisions are coupled, so the spec absorbs them as one coherent edit. Then:
   - fold each accepted decision into the spec where it lives. A local spec file is edited in place; a tracker spec is amended through the tracker doc's operations, or with a comment when the tracker cannot amend the spec itself. Edit the section that owns the decision: Implementation Decisions for technical behaviour, User Stories for user-visible behaviour, Testing Decisions for seams. A deviation rewrites the decision it contradicts; a gap adds the decision the spec was missing. Where several accepted drifts land in one section, make one edit that reads as if the spec had always said it. Keep the spec's rule: no file paths, no code snippets.
   - set each decided drift's `Status` to `accepted` or `rejected`, and write the call and its reason into `Decision`. Leave a deferred drift at `Status: open`.

6. Report. Name the accepted drifts and the spec sections they changed, list the rejected drifts as rework, and name any deferred ones. Leave the rebuild to the user: this skill decides, it does not rework the code.
