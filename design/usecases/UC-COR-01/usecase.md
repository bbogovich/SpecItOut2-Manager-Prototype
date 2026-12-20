---
id: UC-COR-01
title: Triage a bug
status: active
version: 0.1.0
rev: 0
maturity: draft
area: COR
persona: [PER-DEV]
serves: [F-COR-1]
realizes: [F-COR-1.UC-1]
satisfies: [F-COR-1.AC1]
source: [SRC-2#UC-COR-01]
actors: [issue-reviewer agent]
screens: [SCR-COR-01, DLG-SESS-01]
flow: FL-COR-01
hash: a698063d73ae
pins: [definition@0.2.0]
---

G1: Confirm a bug, set its priority and assign it to a work item, or reject it, so that it is ready to diagnose.
P1: A bug is at triage.
T1: The person opens Bugs (⌘5) or the inbox row 'Triage #58' (SCR-SHELL-06).
S1: Bugs lists bugs by label: triage, diagnosed, spec-gap and ready, each with priority, age and the item or session that found it (SCR-COR-01).
S2: The person selects a bug at triage; the detail shows the report, the inherited trace as chips, the evidence and the item's steps (SCR-COR-01).
S3: The person may click Triage with agent; the issue-reviewer agent reviews the bug in a session and proposes duplicates and a priority (DLG-SESS-01).
S4: The person sets the priority and the work item, and clicks Confirm; the bug stays at triage and its next action becomes Diagnose.
S5: Alternatively the person clicks Reject… and gives a reason; the bug is closed as not planned.
X1: S3 — a duplicate is proposed → the person may link it and close this bug as not planned with the link.
X2: S4 — the bug has no work item (found outside any item) → the work item is left empty; diagnosis assigns it (F-TEST-2.AC2).
X3: S4 — the bug holds an active queue entry → edits are refused and the reason names the run (F-IMPL-1.AC7).
O1: Priority and links are set under the person's actor; a rejection is a close with reason not_planned and a comment.
W1: `sio issues list --type bug --label triage`, `sio issues edit <n> --priority high --link …`, `sio issues close <n> --reason not_planned`.
