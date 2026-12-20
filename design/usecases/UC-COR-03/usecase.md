---
id: UC-COR-03
title: Raise an upstream correction
status: active
version: 0.1.0
rev: 0
maturity: stub
area: COR
persona: [PER-DEV]
serves: [F-COR-2]
realizes: [F-COR-2.UC-1]
satisfies: [F-COR-2.AC1, F-COR-2.AC2]
source: [SRC-2#UC-COR-03]
screens: [SCR-COR-01]
hash: eb640b51fe7c
pins: [definition@0.2.0]
---

G1: When the cause is upstream, file the correction on that layer before the fix; the bug waits at spec-gap.
T1: The person clicks Raise correction… on a bug diagnosed to a layer above the code (SCR-COR-01).
