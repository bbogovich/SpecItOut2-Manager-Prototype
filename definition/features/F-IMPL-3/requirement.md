---
id: F-IMPL-3
title: "Inspect an issue: trace, evidence and cost"
status: active
version: 0.2.0
rev: 0
page: FEAT.IMPL
slot: features
order: 3
source: [SRC-2#UC-IMPL-06, SRC-2#UC-IMPL-13, SRC-2#UC-CST-01]
requires: [F-SUITE-1]
hash: 945a333d3a3c
---

G1: A developer reads, in one place, what an issue is, where it comes from, what the agent did and what it cost.
C1: An issue shows its trace: the work item, requirements, decisions, test cases and commits it is linked to.
C2: The hand-off evidence of a finished issue is shown: the tests failing before and passing after, the documents commit and the rescan result.
C3: The issue's comments and its history of labels and queue entries are shown in order.
C4: The issue's cost is shown by task and model.
C5: The developer can edit an issue's work by hand; the agent then re-runs the tests and documents, and the challenger still checks the change.
AC1: Every reference on an issue is shown as a link to the item it names, at the version the issue cites (UC-1).
AC2: An issue at in-review shows the failing-then-passing test evidence and the documents commit, or says which is missing (UC-1).
AC3: The cost of an issue equals the sum of its recorded tasks; an issue without records says so (UC-1).
AC4: After a hand edit, the issue shows the tests, documents and challenger results of the latest run, never those from before the edit (UC-2).
A1: F-SUITE-1
N1: Cost figures in currency appear only when prices are configured.
