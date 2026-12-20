---
id: F-DEF-3
title: Follow work items by derived status
status: active
version: 0.2.0
rev: 0
page: FEAT.DEF
slot: features
order: 3
source: [SRC-2#UC-DEF-13, SRC-2#UC-DEF-14, SRC-2#UC-DEF-19, SRC-2#UXD-19, SRC-2#SCR-DEF-01]
requires: [F-DEF-1]
hash: a55848c54c70
---

G1: The product owner sees every work item of the product in the state its history puts it in, with what is blocking or at risk, and cannot set that state by hand.
C1: Each work item (feature, change request, correction) is placed in one of the stages New, Defined, Designing, Specifying, Implementing and testing, Accepted and delivered, derived from its labels, queue entries and commits.
C2: Overlays show that an item is blocked, suspect, on hold, flagged for architect review or has open bugs, without moving it.
C3: Opening a card shows why it is where it is: the label, issue or commit that put it there.
C4: The owner filters by priority, flag and release, and orders the features in a roadmap with planned releases (V2).
C5: The owner names the features a feature requires; a changed prerequisite makes its dependents suspect (V2).
AC1: Every work item appears in exactly one stage (UC-1).
AC2: An attempt to move a card by dragging is refused with the reason that status is derived (UC-1).
AC3: A blocked, suspect or on-hold item shows its overlay and stays in its stage (UC-1).
AC4: A change made in another app of the suite is reflected in the work item's stage within five seconds (UC-1).
AC5: For any card the owner can open the item that put it in its stage (UC-2).
A1: F-DEF-4
N1: Work items are not objects in the plugins; they are composed from definition issues, queue entries and commits (UXQ-1).
