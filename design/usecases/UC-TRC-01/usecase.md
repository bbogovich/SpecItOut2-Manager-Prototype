---
id: UC-TRC-01
title: Trace a feature forward
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
persona: [all]
serves: [F-TRC-1]
realizes: [F-TRC-1.UC-1]
satisfies: [F-TRC-1.AC1, F-TRC-1.AC3]
screens: [SCR-TRC-01]
source: [SRC-2#UC-TRC-01]
hash: 9c93e35b0edb
pins: [definition@0.2.0]
---

G1: Follow a feature or requirement to everything built from it, and see what is missing on the way.
P1: A feature, requirement or design item exists in a project of the workspace.
T1: The person clicks an ID chip and chooses Trace (⌥⌘T), or opens Trace in the sidebar and enters an ID (SCR-TRC-01).
S1: The trace shows the chosen item in the middle, upstream items to its left and downstream items to its right, in columns: feature, design, requirement, issue, commit, test, documentation, bug, release (SCR-TRC-01).
S2: Each link shows its type, the version it cites and its status (open, closed, verified, released).
S3: The person expands a column to see all its items; a broken or missing link is drawn dashed with "not found".
S4: The person clicks any item; the inspector shows it and Open in <app> goes to its owning app (APP-7).
S5: The person turns on Cost to show implementation cost per requirement (UC-CST-02).
X1: S1 — the ID does not exist → "No item F-99 in this workspace" with the nearest IDs.
X2: S3 — a link goes into a project that is not in the workspace → the item is shown with its qualified ID and "project not in workspace"; Add project… (UC-TRC-05).
X3: S1 — a large chain → each column pages at 50 items with a count.
O1: Nothing is written.
K1: None.
W1: `sio-docs show F-12`, `sio-docs lens F-12` for what cites it; `sio issues list --spec-ref F-12`; `git log --grep "Spec-Ref: F-12"`; there is no `sio trace` command yet (UXQ-1).
