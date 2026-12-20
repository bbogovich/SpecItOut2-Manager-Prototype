---
id: F-DEL-1
title: Accept work items through acceptance items run by the product owner
status: active
version: 0.2.0
rev: 0
page: FEAT.DEL
slot: features
order: 1
source: [SRC-2#UC-TEST-04, SRC-2#UC-TEST-05, SRC-2#UXD-20]
requires: [F-DEF-2]
hash: 8fcf6f54fc3e
---

G1: The product owner tries what was built against the feature's acceptance criteria and accepts the work item only when every acceptance item has passed.
C1: Each work item has acceptance items derived from its criteria, each with steps and the expected result.
C2: The owner records an item's result as passed, failed or waived, with what was observed; a failure files a bug linked to the item.
C3: A waiver needs a reason.
C4: A work item is accepted only when every acceptance item has passed or been waived and its verification items are resolved.
C5: Where the build must be tried, the owner is taken to where it is run and returns with the result.
AC1: Every acceptance criterion of a work item has at least one acceptance item (UC-1).
AC2: A failed acceptance item has a linked bug and keeps the work item from acceptance (UC-1).
AC3: Acceptance records the person and the acting role, and is available only when every item has passed or been waived (UC-2).
AC4: A waived item shows its reason wherever the work item is shown (UC-1).
N1: The plugins have sio items add, result, status and accept. Where the product owner tries the build is open (UXQ-3).
