---
id: UC-CST-03
title: Produce a cost report
status: active
version: 0.1.0
rev: 0
maturity: draft
area: CST
persona: [PER-SOLO]
serves: [F-CST-1]
realizes: [F-CST-1.UC-1]
satisfies: [F-CST-1.AC1, F-CST-1.AC2, F-CST-1.AC3, F-CST-1.AC4]
screens: [SCR-CST-01]
source: [SRC-2#UC-CST-03]
hash: 5ea821d99a88
pins: [definition@0.2.0]
---

G1: Produce a cost report by requirement, area, model or month, and export it as CSV.
T1: The person opens Library, Reports, Cost (SCR-CST-01).
S1: The report shows a table for the chosen grouping with tokens, requests and, when pricing is set, price (SCR-CST-01).
S2: The person changes the grouping (requirement, issue, task, model, agent) or the period, and clicks Export CSV.
X1: S1 — no pricing configured → the price column is absent and a note says how to set it.
W1: `sio-cost report --by requirement`, `sio-cost report --by model`; `vio-cost report --by issue` for a prototype.
