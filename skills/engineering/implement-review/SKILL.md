---
name: implement-review
description: "Review a finished implementation against its written design: inventory omissions, deviations and additions, let the user decide each, then write the decisions back to the design and spec."
disable-model-invocation: true
---

Review a finished implementation against the written design it was meant to follow. The build has already finished: this skill reports the places where the design and the code disagree or where the design was silent, has the user decide each one, and writes the decisions back to the design and spec. It never changes code, and it never changes how `implement` or `implement-spec` work.

## The three findings

A finding is one contract-level difference between the design and the build. Contract-level includes observable behaviour, interfaces, data shapes, defaults, ordering, boundaries, performance limits, failure and error handling, permissions, audit, logging, health and metric fields that a requirement names, configuration keys, build and release facts that a requirement names, test and acceptance seams, and cross-repository, database or toolchain integration that a requirement names. Private helpers, log wording, formatting and other unobservable internals are not findings.

- An **omission** is a behaviour the design or a ticket required and the code does not have.
- A **deviation** is a behaviour the design required one way and the code does another.
- An **addition** is a behaviour or detail the design never decided and the code chose.

Classify each finding as exactly one of the three, in this order: omission, deviation, addition. When the design required A and the code does B while A is absent, record an omission and put B in the evidence.

## Inputs

- **The design.** The design doc owns technical decisions, the spec owns scope and acceptance, and the tickets own each unit's scope. A finding's `Design` field cites the section or acceptance criterion that owns the statement, or records that the design does not cover it.
- **Cited documents and plans.** The design also includes any document the design doc, the spec or a ticket cites for a point: an ADR, a coding standard, a contract, an implementation plan or a decision log kept with the feature. Read the cited document before judging that point. When a requirement says "follow the project convention" or names one, that convention is part of the design.
- **The build.** The diff in each repository the implementation touched, from its base commit to the commit under review, plus the code and tests the diff names.
- **The reason.** Tickets do not carry an implementation-decisions section. Derive why the code did what it did from the code, the tests and the commit messages, and write "unknown" when they do not settle it. Never invent a reason.

Resolve the feature from what the user passes: a spec path, a ticket, a branch, or a feature name. Look under `.scratch/<feature>/` for `spec.md` and `issues/`. Ask for the feature name when there is no spec, and for the base commit or the ticket set when the branch does not settle them. Ask where the review directory belongs when the project does not use the local markdown tracker.

The base commit is the merge-base between the branch under review and the branch it will merge into. When the implementation spans several repositories, collect the base and the diff in each of them.

## Conflicting sources

The design doc, the spec and the tickets sometimes disagree, and the design doc sometimes contradicts itself. The design doc owns technical decisions, the spec owns scope and acceptance, and the tickets own each unit's scope, so the source that owns the point wins. Report the other source as stale. A ticket that still states an older requirement does not override the design doc or the spec. When the design doc contradicts itself, or the owning source is not clear, put the conflict to the user before classifying, and do not pick a side silently.

## Discovery

Discovery is a coverage exercise, not a reading exercise. Build three ledgers before writing any finding, and leave no row blank.

1. **Statements.** Number every normative statement in the written design: the design doc, the spec, the tickets, the documents they cite, and any implementation plan or decision log kept with the feature. A row records the source, the statement, and the behaviour it owns. A table of keys, fields or endpoints contributes one row per item the requirement names, not one row for the whole table.
2. **Acceptance.** One row per ticket acceptance criterion and per "What to build" clause.
3. **Diff.** One row per hunk that changes observable behaviour, a contract or an operation. For a refactor, add one row per behaviour that was removed, merged, renamed or replaced. A file row may carry the verdict only for files with no such hunk, such as tests, package metadata or formatting.

Give every row a verdict: implemented as written, implemented differently, missing, design-silent choice, or no contract-level difference. Cite the code, test or document that settles it. A row without a verdict is unfinished: name it in the report and do not drop it.

Two verdicts need extra care:

- **Implemented as written** is not a pass by itself. For each such row, name the contract-level degrees the statement leaves open: a default, a limit, an error code, a persisted state, an ordering or precedence, the scope or caller, a configuration key, a fallback, an audit field or a log field. Where the code fixes one of them, record that choice as its own design-silent row; do not let the statement hide it.
- **A source conflict is not a verdict.** Report the conflict, then still classify the build against the source that owns the point, as the Conflicting sources section says.

A diff hunk no statement covers is a design-silent choice even when it looks like an internal mechanism. Record the specific choice, with evidence, and drop it only if it is not contract-level.

Walk the contract surface a row touches, not only the feature's own code:

- endpoints, interfaces and contracts;
- data shapes, defaults, indexes and migrations;
- state machines, ordering and concurrency;
- error codes, failure paths and fallbacks;
- permissions and caller identity;
- audit, logging, health and metrics fields a requirement names;
- configuration keys and their failure rules;
- build and release coordinates, versions and conventions a requirement names;
- tests and acceptance seams the design names;
- cross-module and cross-repository wiring;
- database dialects, toolchain renderers and third-party integration points.

Record a finding for every contract-level difference the ledgers expose. A contract-level choice no statement covers is an addition even when it looks minor. When a requirement names another repository, base library, toolchain or application, open that place instead of judging from the feature's code alone.

For every candidate, verify against the code and tests. Evidence points to a file and line, or to a test, never to a commit message or a recollection. Drop internal details and drop anything already recorded in the review files, then write the remaining findings to the review files.

When the design and the diff are large, split discovery across fresh subagents by design section or ticket. Give every subagent the same ledgers and have it return its rows and verdicts. Merge the ledgers before writing findings, and report any row no subagent covered.

## The review files

Write `.scratch/<feature>/review/omissions.md`, `deviations.md` and `additions.md`, one file per kind, and leave them uncommitted. Write all three files even when a kind has no findings, with its table empty. Write the titles and evidence in the language of the design.

The ledgers are working state, not review files. Report their row counts and verdicts in the inventory; do not write them into the review files.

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
- Never leave a ledger row without a verdict, and never drop a candidate because it looks minor.
