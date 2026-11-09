---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work, and every **drift** recorded beside the spec.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Start every subagent with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph. Resolve the **drifts** directory (see **Drifts**), creating it if needed, and pass its absolute path to every implementer you dispatch.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use **implementer subagents** to implement each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - records every drift its ticket produced as one file in the drifts directory, and names the files when it reports done;
   - merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch. Fix all issues raised by the code review in a single **implementer subagent**, except findings a drift already records: a recorded departure is the spec's to absorb, not the run's to undo.

8. If a draft PR exists, mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch. Either way, point the user at the drifts folder. When the run recorded drifts, tell the user to run `/drift-review` to decide them.

9. Clean up all **implementer subagent** worktrees.

## Drifts

Builds drift from their specs. A **drift** is one such place: a **deviation**, where the spec decided one thing and the code does another, or a **gap**, where the spec never decided and the code had to.

The test is surprise. If a reader of the spec would be surprised by what the code does, it is a drift. Naming a helper is not a drift. A retry cap the spec never set is.

Record drifts, never resolve them. Every drift starts at `Status: open` and `Decision: pending`. A later review pass decides it: `accepted` when the design absorbs the drift and the spec is updated to match, `rejected` when the code is reworked to match the spec, with the call and its reason in `Decision`.

Write one file per drift under `drifts/`, beside the spec, named `<ticket>-<slug>.md` with the ticket's reference first, so parallel implementers never collide on a filename. When the spec lives on a tracker rather than in a file, put them under `.scratch/<feature-slug>/drifts/`, kebab-casing the spec's title into the slug. Write them in the main checkout, not in the worktree: drifts do not join the integration branch, and the run does not commit them. A ticket that ended up keeping to its spec writes no file, and that is a fair result.

The orchestrator gives every implementer this template along with the path.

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
