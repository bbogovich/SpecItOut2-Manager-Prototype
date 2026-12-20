---
id: UC-TEST-03
title: File a bug from a failed item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TEST
persona: [PER-QA]
serves: [F-TEST-2]
realizes: [F-TEST-2.UC-1]
satisfies: [F-TEST-2.AC1, F-TEST-2.AC3]
source: [SRC-2#UC-TEST-03]
screens: [DLG-TEST-01, SCR-TEST-02, SCR-COR-01]
hash: b86b7a965640
pins: [definition@0.2.0]
---

G1: File a bug that inherits every reference of the failed item and lands at triage for the developer.
P1: The tester has recorded a failed observation on an item (UC-TEST-02).
T1: The person clicks Fail and file bug… in the run view (SCR-TEST-02).
S1: The sheet opens prefilled (DLG-TEST-01): title from the item and the first line of the observation, the steps, the expected and observed results, the evidence, and the inherited references as chips: item, work item, requirement, test case and build.
S2: The person edits the title, picks a priority and adds details if needed.
S3: The person clicks File bug.
S4: The app records the failed result and files the bug in one command, linked to the item.
S5: The run view shows Failed with the new bug chip; the developer's Bugs view lists the bug at triage and the inbox shows it to the Developer (SCR-COR-01).
X1: S1 — an open bug already exists for this item → the sheet offers 'Add to #58' as a comment instead of a new bug.
X2: S4 — the command fails → PAT-5 banner; the result is not recorded half-way and the draft is kept.
O1: A bug issue of type bug at triage that cites the item, work item, requirement and test case; the item's result is fail with the bug number.
W1: `sio items result <item> --outcome fail --observed 'text' --bug`; then `sio issues show <bug>`.
