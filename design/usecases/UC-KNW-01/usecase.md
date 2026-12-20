---
id: UC-KNW-01
title: Monitor vault use and effectiveness
status: active
version: 0.1.0
rev: 0
maturity: stub
area: KNW
persona: [PER-ADM]
serves: [F-KNW-2]
realizes: [F-KNW-2.UC-1]
screens: [SCR-KNW-01]
source: [SRC-2#UC-KNW-01, SRC-8#vault-monitor]
hash: 28668d1beef0
pins: [definition@0.2.0]
---

G1: See queries, weak matches, feedback and effectiveness of the vault over time.
T1: The person opens Library, Vault (⇧⌘V) (SCR-KNW-01).
S1: The monitor shows the period's query count, hit rate, weak matches and feedback, from `sio-vault stats`, and the list of queries (SCR-KNW-01).
