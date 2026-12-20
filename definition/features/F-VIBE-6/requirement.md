---
id: F-VIBE-6
title: Audit and graduate
status: active
version: 0.2.0
rev: 0
page: FEAT.VIBE
slot: features
order: 6
source: [SRC-4#14, SRC-4#16, SRC-4#vibe-audit, SRC-4#vibe-graduate]
requires: [F-VIBE-3]
hash: bfaaa4828bb0
---

G1: A person keeps the prototype's documents and code honest with periodic audits and, when the prototype has proven the idea, moves it into SpecItOut projects, leaving the prototype frozen as a record.
C1: An audit is offered when the health check says one is due, before graduation, and on request; it corrects the documents and files refactor issues for code.
C2: Graduation checks readiness (clean state, documents consistent, acceptance criteria, design coverage, test cases, no open questions, health not red) and lists what fails.
C3: Gaps the person accepts are recorded as known gaps; the decision to graduate is recorded by the person.
C4: Graduating stops the run, freezes the prototype with tags on its three branches, then creates the target SpecItOut projects with references back.
C5: A frozen prototype is read-only; it never plays and is never converted.
AC1: When an audit is due, it is shown; running it files one audit issue and, afterwards, marks the audit done (UC-1).
AC2: The readiness check lists each condition as passing or failing with the reason (UC-2).
AC3: Known gaps are recorded with their text, and the graduation decision is recorded with the person's identity (UC-2).
AC4: Freezing happens only with the run stopped, and tags the code, documents and issues branches (UC-2).
AC5: Each new repository is a SpecItOut project with its reference to the prototype and the SpecItOut plugin enabled (UC-2).
AC6: After graduation the prototype shows as frozen, offers no play, and can only be read (UC-2).
N1: Built by `vio health`, `vibe-audit`, `vio graduate --check|--freeze|--to`.
