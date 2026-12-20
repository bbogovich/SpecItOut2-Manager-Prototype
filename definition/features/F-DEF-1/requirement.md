---
id: F-DEF-1
title: Capture features and change requests from a brief
status: active
version: 0.2.0
rev: 0
page: FEAT.DEF
slot: features
order: 1
source: [SRC-2#UC-DEF-01, SRC-2#UC-DEF-05, SRC-2#UC-DEF-06, SRC-2#UXD-19]
hash: 5cf9e83b5bab
---

G1: A product owner turns a short brief into a proposed feature, or into a change request to an approved feature, and an agent drafts the wording.
C1: A feature is filed from a brief of a few sentences with a priority; the brief is kept verbatim as the request's origin.
C2: An agent drafts the feature's criteria, goal-level use cases and personas, and a second agent reviews the draft before the owner sees it.
C3: A change request names the feature it changes and its kind: additive, which adds criteria, or a revision, which names every criterion it replaces.
C4: A change request records the version of the definition it was filed against and can be filed while the feature has work in flight; it is then its own work item.
C5: The owner can change a feature by editing its current wording; the difference becomes the body of a change request (V2).
C6: A failed filing leaves nothing recorded and keeps what the person typed.
AC1: A filed feature is listed as a proposed work item with the brief quoted verbatim, and the agent's draft is attached to it when the agent finishes (UC-1).
AC2: A revision that names no superseded criterion is refused, and the refusal says why (UC-2).
AC3: A filed change request shows the definition version it was filed against and the criteria it supersedes (UC-2).
AC4: When filing fails, no item exists and the brief is still on screen to retry (UC-1).
AC5: A change request to a feature already in design or later is listed as its own work item, with the feature named (UC-2).
A1: F-DEF-2
A2: F-DEF-3
N1: Definition-kind issues exist in the plugins as types feature, change-request, correction, clarification and spike; the UX proposal's needs-review is the label triage as built.
