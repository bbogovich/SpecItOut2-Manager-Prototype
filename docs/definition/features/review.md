---
title: "Features: Code review"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.REV
---

# Features: Code review

**App:** BuildItOut. **Stage:** Implement.

### F-REV-1 — Review a work item once, by requirement

**Requires:** F-SUITE-1

**Problem.** Reviewing every issue's diff separately repeats work and loses the question that matters: does the code do what each requirement says. A late change can slip in after approval.

**Change.** The review is one per work item, organised by requirement, with every diff one step away. Approval is tied to the tree that was read.

**F-REV-1.UC-1 — Review a work item's changes by requirement**

**Actor:** PER-DEV, acting as Developer, or PER-ARC

**Precondition:** A work item has issues at in-review.

**Goal:** Judge the whole work item's change once.

**Outcome:** The reviewer has read every change and its requirement.

**F-REV-1.UC-2 — Approve the review**

**Actor:** PER-DEV, acting as Developer, or PER-ARC

**Precondition:** The review has been read and no correction is open.

**Goal:** Approve so that the work item can merge.

**Outcome:** The approval is bound to the reviewed tree.

**F-REV-1.UC-3 — Review only what changed since the last review**

**Actor:** PER-DEV

**Precondition:** A correction was made after a review.

**Goal:** Review the delta.

**Outcome:** The reviewer has seen every change made since the last look.

**F-REV-1.UC-4 — Open the diff behind a change**

**Actor:** PER-DEV, PER-ARC

**Precondition:** A review is open.

**Goal:** See the exact diff for a change in one step.

**Outcome:** The reviewer has seen the code, not only the summary.

### F-REV-2 — Ask about a change and request corrections

**Requires:** F-SUITE-1

**Problem.** A reviewer who doubts a change has to leave the review to ask, and a finding loses its context when it becomes an issue.

**Change.** Questions and findings are made on the change itself and carry their trace into the issue they create.

**F-REV-2.UC-1 — Ask about a change**

**Actor:** PER-DEV, acting as Developer

**Precondition:** A review is open.

**Goal:** Get an answer about a change without leaving the review.

**Outcome:** The question and answer are kept with the review.

**F-REV-2.UC-2 — Request a correction**

**Actor:** PER-DEV

**Precondition:** A review is open and a change is wrong.

**Goal:** File a correction that inherits the trace.

**Outcome:** A correction issue exists and the work item waits for it.

**F-REV-2.UC-3 — Raise a specification problem from review**

**Actor:** PER-DEV, PER-ARC

**Precondition:** The code follows a requirement that is wrong.

**Goal:** Send the problem to the specification instead of changing the code.

**Outcome:** A specification correction exists and cites the review.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
