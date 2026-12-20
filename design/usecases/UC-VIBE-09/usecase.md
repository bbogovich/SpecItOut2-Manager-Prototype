---
id: UC-VIBE-09
title: Read the status in five lines
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
serves: [F-VIBE-3]
realizes: [F-VIBE-3.UC-2]
satisfies: [F-VIBE-3.AC6]
screens: [SCR-VIBE-01]
source: [SRC-4#vibe-status]
hash: ce6165705047
pins: [definition@0.2.0]
---

G1: Know in a glance what the prototype is doing and what changed, in five lines.
P1: A prototype is open.
T1: The strip at the top of the Run view, the menu-bar status, or the Inbox row for the prototype.
S1: The strip shows five lines: run state and run id, queue counts (planned, waiting, in-progress, done, failed), code health, audit due, and documents changed since the last look (SCR-VIBE-01).
S2: Each line is a link: the queue line goes to the entries, the health line to the Health view, the changes line to the Site view (SCR-VIBE-01).
X1: S1 — the prototype is frozen → the first line reads "frozen at proto-v0.7, graduated to CallSheet-Spec" and the rest are read-only.
O1: Nothing is recorded.
K1: No gate.
W1: The `vibe-status` skill runs `vio run status`, `vio health` and `vio-docs changes <from> <to> --tier definition` and reports in five lines.
