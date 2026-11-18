---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

The design being built is the spec or ticket the work came from. When there is one, call the Skill tool with "drift-recording" before building and resolve the drifts folder it describes, then record every place the build departs from the design: one file per drift, named after the ticket. Record the drift and move on, leaving it open for the user to decide. Work that exists only in this conversation has no design to depart from, so it records no drifts.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "code-review" to review the work.

Commit your work to the current branch, leaving the drift files out of the commit.

Report the drifts folder and every drift file written. When any are still open, tell the user to run `/drift-review` to decide them.
