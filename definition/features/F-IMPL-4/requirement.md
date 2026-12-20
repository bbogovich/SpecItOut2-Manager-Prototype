---
id: F-IMPL-4
title: Keep the ledger, upstream changes and forge in step
status: active
version: 0.2.0
rev: 0
page: FEAT.IMPL
slot: features
order: 4
source: [SRC-2#UC-IMPL-07, SRC-2#UC-IMPL-08, SRC-2#UC-IMPL-09]
requires: [F-SUITE-1]
hash: ad1e5b688858
---

G1: A developer sees where the implementation lags the specification, applies upstream changes, and settles disagreements between the forge and the issues store.
C1: Requirements implemented at an older version are listed with the clauses that changed.
C2: When an upstream tier moved, the hand-offs and suspect items are listed and reconciliation is run.
C3: Where the forge and the local issues store disagree, each conflict is shown and settled.
AC1: Every requirement whose ledger row is older than the specification is listed once with the clauses to apply (UC-1).
AC2: Reconciliation is shown as a dry run first and changes nothing until the person confirms (UC-2).
AC3: Each forge conflict shows both sides and is settled by an explicit choice; none is settled silently (UC-3).
A1: F-SUITE-1
