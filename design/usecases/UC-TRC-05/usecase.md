---
id: UC-TRC-05
title: Inspect a chain across projects
status: active
version: 0.1.0
rev: 0
maturity: stub
area: TRC
persona: [PER-ARC]
serves: [F-TRC-1]
realizes: [F-TRC-1.UC-1]
screens: [SCR-TRC-01]
source: [SRC-2#UC-TRC-05]
hash: c03bb3e97c8d
pins: [definition@0.2.0]
---

G1: Follow a chain across domain projects through qualified IDs, at their pinned versions.
T1: A trace link cites a qualified ID such as `Calendar:F-3`.
S1: The trace opens the other project's item at the pinned version when the project is in the workspace (SCR-TRC-01).
