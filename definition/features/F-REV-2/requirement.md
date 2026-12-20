---
id: F-REV-2
title: Ask about a change and request corrections
status: active
version: 0.2.0
rev: 0
page: FEAT.REV
slot: features
order: 6
source: [SRC-2#UC-REV-03, SRC-2#UC-REV-04, SRC-2#UC-REV-09]
requires: [F-SUITE-1]
hash: 25df085a496a
---

G1: A reviewer asks about a change without leaving the review, and turns a finding into a correction that keeps its trace.
C1: A comment on a line or symbol is answered by an agent inside the review.
C2: A finding becomes a correction issue that inherits the work item, the requirement and the review item.
C3: When the code follows a flawed requirement, the finding becomes a specification correction instead.
AC1: A comment on a change is answered in the review and the answer cites the code it read (UC-1).
AC2: A requested correction names the work item, requirement and review item it came from (UC-2).
AC3: A finding filed as a specification correction does not block the work item's other changes from approval (UC-3).
A1: F-REV-1
