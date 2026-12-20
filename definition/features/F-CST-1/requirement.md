---
id: F-CST-1
title: Cost per issue, requirement and model
status: active
version: 0.2.0
rev: 0
page: FEAT.CST
slot: features
order: 1
source: [SRC-2#UC-CST-01, SRC-2#UC-CST-02, SRC-2#UC-CST-03]
hash: 03047b0708ac
---

G1: A person sees what the work costs, per issue, per requirement and per model.
C1: Cost is reported by requirement, issue, task, model or agent, and by period.
C2: Tokens are always shown; a price only when pricing is configured.
C3: A report can be exported.
AC1: A report by issue lists every issue with recorded cost and its tokens (UC-1).
AC2: A report by requirement matches the sum of its issues (UC-1).
AC3: A report exports as CSV (UC-1).
AC4: With no pricing configured, no price is shown or estimated (UC-1).
A1: F-SESS-5
N1: Uses `sio-cost report --by …` / `vio-cost report --by …`.
