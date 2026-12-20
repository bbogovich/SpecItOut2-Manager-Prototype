---
id: F-SPEC-2
title: Refine drafted requirements with agents
status: active
version: 0.2.0
rev: 0
page: FEAT.SPEC
slot: features
order: 2
source: [SRC-2#UC-SPEC-02, SRC-2#UC-SPEC-12, SRC-2#UC-SPEC-05]
requires: [F-SPEC-1]
hash: 5d6d32896be0
---

G1: A specification maintainer gets precise, consistent requirements and test cases from agent drafts, and sees each change against the base before anyone approves it.
C1: An agent drafts requirement clauses, prose and test cases for each arrived item on a working branch of the specification, leaving the approved text unchanged.
C2: A second agent reviews the drafts for precision and consistency with the rest of the specification and states its findings.
C3: The maintainer edits a draft directly or comments to an agent, and each revision is shown against the base.
C4: The checker runs over the drafts and its findings are shown before approval is possible.
C5: A requirement that contradicts the feature it implements is raised with its owner and corrected there first (V2).
C6: The maintainer sets prerequisites and product scope on a requirement so ordering and coverage count only what applies (V2).
AC1: Each drafted item is shown with its base text and a diff of clauses, prose and test cases (UC-1).
AC2: Approved text is unchanged until a change set is applied (UC-1).
AC3: A failing check is listed with the item and clause at fault, and the change set cannot be marked ready while it fails (UC-1).
AC4: A maintainer's edit and an agent's revision are both kept in the item's history (UC-1).
A1: F-SPEC-4
