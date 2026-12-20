---
id: F-COR-2
title: Approve fixes and raise upstream corrections
status: active
version: 0.2.0
rev: 0
page: FEAT.COR
slot: features
order: 10
source: [SRC-2#UC-COR-03, SRC-2#UC-COR-04]
requires: [F-SUITE-1]
hash: e17121b662df
---

G1: A developer corrects the layer at fault before the code, and approves each fix with its regression item.
C1: When the cause is upstream, a correction is filed on that layer and the bug waits.
C2: When the correction is approved, the bug returns to diagnosed and then ready.
C3: A fix is approved by a person together with a regression item that would have caught the bug.
AC1: A bug diagnosed to an upstream layer waits at spec-gap and cites the correction (UC-1).
AC2: When the correction is approved the bug leaves spec-gap without the developer filing anything (UC-1).
AC3: A fix cannot be approved without a regression item (UC-2).
A1: F-COR-1
