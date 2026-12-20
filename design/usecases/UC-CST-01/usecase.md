---
id: UC-CST-01
title: See an issue's cost
status: active
version: 0.1.0
rev: 0
maturity: stub
area: CST
persona: [PER-DEV]
serves: [F-CST-1]
realizes: [F-CST-1.UC-1]
screens: [SCR-IMPL-02, SCR-CST-01]
source: [SRC-2#UC-CST-01]
hash: 7e97e3a95924
pins: [definition@0.2.0]
---

G1: See an issue's cost: tokens by task and model, with the price when pricing is set.
T1: The person opens an issue's detail (SCR-IMPL-02), which shows its cost from `sio-cost report --by task`.
