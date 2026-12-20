---
title: "Features: Accept and deliver"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.DEL
---

# Features: Accept and deliver

**App:** SpecItOut. **Stage:** Test, Deliver.

### F-DEL-1 — Accept work items through acceptance items run by the product owner

**Requires:** F-DEF-2

**Problem.** Tests written by developers show the code meets its specification. They do not show that the product is what the owner asked for.

**Change.** The owner runs the acceptance items against the feature's own criteria, files bugs for what fails, and accepts the work item once nothing is open.

**F-DEL-1.UC-1 — Try the feature against its criteria**

**Actor:** PER-PO

**Precondition:** A work item has implemented and verified changes.

**Goal:** Run each acceptance item and record the result.

**Outcome:** Every item has a result; failures have bugs.

**F-DEL-1.UC-2 — Accept a work item**

**Actor:** PER-PO

**Precondition:** Every acceptance item has passed or been waived.

**Goal:** Decide that a work item is accepted.

**Outcome:** The work item is accepted with the person and role recorded.

### F-DEL-2 — Assemble, check and decide a release

**Requires:** F-DEL-1

**Problem.** A release is easy to declare and hard to take back. The owner needs the facts in one place before deciding, and a record that nobody can quietly rewrite.

**Change.** The owner assembles the candidate, reads the readiness report and the notes, and decides. A go writes a permanent record and the tag; a no-go changes nothing.

**F-DEL-2.UC-1 — Prepare a release candidate**

**Actor:** PER-PO with a release-writing agent.

**Precondition:** At least one work item is accepted.

**Goal:** Assemble the candidate and see everything that blocks it, with draft notes.

**Outcome:** The candidate lists its work items, its blockers and its notes.

**F-DEL-2.UC-2 — Decide go or no-go**

**Actor:** PER-PO and PER-DEV.

**Precondition:** A candidate has no unresolved blocker.

**Goal:** Decide whether the release goes out.

**Outcome:** A go is a recorded and tagged release; a no-go leaves the candidate for more work.

### F-DEL-3 — Publish sites and bring release feedback back

**Requires:** F-DEL-2

**Problem.** A release is not finished until people can read its documentation, and what users say about it is lost unless it re-enters the definition.

**Change.** Sites are published per release and feedback is filed as new work that remembers its release.

**F-DEL-3.UC-1 — Publish the documentation of a release**

**Actor:** PER-DEV.

**Precondition:** A release was recorded.

**Goal:** Publish each repository's site for the release.

**Outcome:** Each site shows the released version.

**F-DEL-3.UC-2 — Turn release feedback into work**

**Actor:** PER-PO

**Precondition:** A release was recorded.

**Goal:** File feedback as features or change requests linked to the release.

**Outcome:** New items exist and name the release.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
