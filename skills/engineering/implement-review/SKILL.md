---
name: implement-review
description: "Review a finished implementation against its written design: inventory omissions, deviations and additions, let the user decide each, then write the decisions back to the design and spec."
disable-model-invocation: true
---

Review a finished implementation against the written design it was meant to follow. The build has already finished: this skill reports the places where the design and the code disagree or where the design was silent, has the user decide each one, and writes the decisions back to the design and spec. It never changes code, and it never changes how `implement` or `implement-spec` work.

## The three findings

A finding is one contract-level difference between the design and the build. Internal details such as private helpers, log wording and formatting are not findings.

- An **omission** is a behaviour the design or a ticket required and the code does not have.
- A **deviation** is a behaviour the design required one way and the code does another.
- An **addition** is a behaviour or detail the design never decided and the code chose.

Classify each finding as exactly one of the three, in this order: omission, deviation, addition. When the design required A and the code does B while A is absent, record an omission and put B in the evidence.

## Inputs

- **The design.** The design doc owns technical decisions, the spec owns scope and acceptance, and the tickets own each unit's scope. A finding's `Design` field cites the section or acceptance criterion that owns the statement, or records that the design does not cover it.
- **The build.** The diff in each repository the implementation touched, from its base commit to the commit under review, plus the code and tests the diff names.
- **The reason.** Tickets do not carry an implementation-decisions section. Derive why the code did what it did from the code, the tests and the commit messages, and write "unknown" when they do not settle it. Never invent a reason.

Resolve the feature from what the user passes: a spec path, a ticket, a branch, or a feature name. Look under `.scratch/<feature>/` for `spec.md` and `issues/`. Ask for the feature name when there is no spec, and for the base commit or the ticket set when the branch does not settle them. Ask where the review directory belongs when the project does not use the local markdown tracker.

The base commit is the merge-base between the branch under review and the branch it will merge into. When the implementation spans several repositories, collect the base and the diff in each of them.

## Conflicting sources

The design doc, the spec and the tickets sometimes disagree, and the design doc sometimes contradicts itself. The design doc owns technical decisions, the spec owns scope and acceptance, and the tickets own each unit's scope, so the source that owns the point wins. Report the other source as stale. A ticket that still states an older requirement does not override the design doc or the spec. When the design doc contradicts itself, or the owning source is not clear, put the conflict to the user before classifying, and do not pick a side silently.

## Discovery

Work the design as a checklist, not as background reading.

1. List the design's contract-level statements: observable behaviour, interfaces, data shapes, defaults, error handling, ordering, boundaries and performance limits.
2. For each statement, find the code and tests that implement it. If it is absent, candidate omission. If it is implemented another way, candidate deviation.
3. Read the diff for contract-level behaviour the code adds that no statement covers: candidate addition.
4. Verify every candidate against the code and tests. Evidence points to a file and line, or to a test, never to a commit message or a recollection.
5. Drop internal details and drop anything already recorded in the review files.
6. Write the remaining findings to the review files.

When the design and the diff are large, discovery can run in a fresh subagent. Give it the paths and the rules above, and have it write the files and return the inventory.

## The review files

Write `.scratch/<feature>/review/omissions.md`, `deviations.md` and `additions.md`, one file per kind, and leave them uncommitted. Write all three files even when a kind has no findings, with its table empty. Write the titles and evidence in the language of the design.

Each file opens with a table of its entries, then one section per entry:

| ID | Title | Status | Decision |
| --- | --- | --- | --- |
| O-01 | ... | open | |

### O-01 Title

- **Kind:** omission
- **Design:** the section or acceptance criterion that owns the statement
- **Built:** file:line, the test that shows it, or "not found" with the places checked
- **Why:** the constraint that forced the choice, or "unknown"
- **Impact:** what it changes for the contract, for later tickets, or for the user
- **Decision:**
- **Status:** open
- **Applied:**

IDs carry the kind's initial: `O-` for omission, `D-` for deviation, `A-` for addition.

`Decision` is `update-design`, `update-code` or `defer`. `Status` is `open`, `decided`, `applied` or `deferred`. `applied` requires evidence in `Applied`: the design section changed, the commit, or the test. A finding with no decision stays open and is named in the report. Never close a finding silently.

## Decide with the user

1. After discovery, report only the inventory: the count and one-line titles per file. Do not ask for decisions. When there are no findings, say so and stop.
2. Call the Skill tool with `grilling`. Put the findings to the user in batches of at most 10; a batch is one round. Each question carries the design statement or its absence, what the code does, why, the impact, and your recommended decision. Word each question so yes accepts the recommendation.
3. A finding whose decision depends on another open finding moves to a later round. A deferred finding records the reason and the condition that reopens it.
4. When every finding is decided or deferred, show one plan: each design or spec section that changes, each finding that returns to code, and each deferred finding. Wait for the user to confirm it.

## Apply the decisions

Apply in one pass, only after the user confirms:

- `update-design` edits the written design where the decision lives: the design doc for a technical decision, the spec when scope or acceptance changes. A deviation rewrites the decision it contradicts, an addition writes the decision the design was missing, and an omission deletes or narrows the requirement the code did not meet. Edit the owning section so it reads as if the design had always said this.
- `update-code` leaves the finding in its file as a rework item. Do not touch the code; the user runs the rework separately.
- `defer` records the reason and the condition that reopens it.
- Set `Decision` and `Status` on every decided finding and update its table row. An `update-design` finding becomes `applied` with the design section as evidence. An `update-code` finding becomes `decided` until a later review verifies the code.

Report the design sections changed, the rework items, and the deferred findings.

## Re-running

Read the existing review files first. Re-check every `applied` finding against the design and the code; if its evidence no longer holds, reopen it as `decided` with a note. Re-check every `open`, `decided` and `deferred` finding against the current build, and do not discover it again. Then discover only the differences not yet recorded.

## Boundaries

- Never change code, tests or commits during the review.
- Never change `implement` or `implement-spec`, and never require the implementation to record anything while it builds.
- Never record an internal implementation detail.
- Never invent a reason the code and the history do not support.
