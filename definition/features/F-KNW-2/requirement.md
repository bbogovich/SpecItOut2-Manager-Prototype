---
id: F-KNW-2
title: Monitor vault use and effectiveness
status: active
version: 0.2.0
rev: 0
page: FEAT.KNW
slot: features
order: 2
source: [SRC-2#UC-KNW-01, SRC-2#UC-KNW-02, SRC-8#vault-monitor]
requires: [F-KNW-1]
hash: 64e2a754e794
---

G1: An administrator sees how the vault is used and whether it helps.
C1: Queries, weak matches, feedback and effectiveness are shown over time.
C2: A single query shows its matches, scores and the neighbourhood of linked notes.
C3: The curator's findings (dangling links, duplicates, contradictions) are shown.
AC1: The monitor lists every logged query of the period with its result count and feedback (UC-1).
AC2: A query opens to its matches with scores and a graph of their links (UC-1).
A1: F-KNW-1
N1: Reads the vault's own query log and statistics through `sio-vault stats`.
