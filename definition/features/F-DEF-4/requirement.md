---
id: F-DEF-4
title: Hold, resume and withdraw work items
status: active
version: 0.2.0
rev: 0
page: FEAT.DEF
slot: features
order: 4
source: [SRC-2#UC-DEF-11, SRC-2#UC-DEF-12]
requires: [F-DEF-3]
hash: ee2b075f5d01
---

G1: The product owner sets a work item aside, brings it back where it was, or withdraws it, and everyone downstream is told.
C1: An item on hold leaves the active stages, keeps its state and its history, and returns to the same state when resumed.
C2: A hold or withdrawal records a reason and the person and role who decided it.
C3: Withdrawing an item closes its open downstream issues as not planned and reports any change already merged to the developer.
C4: Withdrawing is confirmed with the consequences listed first.
AC1: A resumed item is in the stage it was in when it was put on hold (UC-1).
AC2: A held item is shown as on hold with its reason (UC-1).
AC3: A withdrawal lists the downstream issues it will close and any merged code before the owner confirms (UC-2).
AC4: After a withdrawal no downstream issue of the item is open (UC-2).
N1: The plugins have the deferred label and the close reason not_planned; hold, resume and withdraw as one command on a work item need a client command not yet in the plugins (UXQ-1).
