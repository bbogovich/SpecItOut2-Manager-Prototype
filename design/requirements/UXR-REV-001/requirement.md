---
id: UXR-REV-001
title: Approval is bound to the reviewed tree
status: active
version: 0.1.0
rev: 0
maturity: draft
area: REV
serves: [F-REV-1]
applies_to: [SCR-REV-01, DLG-GATE-01]
source: [SRC-2#UC-REV-06]
hash: 3f9120599077
pins: [definition@0.2.0]
---

C1: The app MUST record the tree hash of the work item as it was when the person read the change map, and show it in the approval evidence.
C2: The app MUST compare the current tree with the recorded hash when the gate opens, when the person approves and when the merge starts.
C3: When the hashes differ the app MUST warn, name the changed files, disable Approve and offer the delta review.
C4: The recorded hash MUST be written with the approval so that a later reader can check what was approved.
V1: Read a work item, push a new commit to its branch, open the gate; the sheet warns and Approve is disabled.
V2: Approve; the approval comment on each issue names the tree hash.
