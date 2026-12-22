---
id: SCR-KNW-01
title: Vault monitor
status: active
version: 0.1.2
rev: 2
maturity: draft
area: KNW
kind: View
serves: [F-KNW-2, F-KNW-3]
satisfies: [F-KNW-2.AC1]
uses: [APP-6]
source: [SRC-8#vault-monitor, SRC-2#SCR-KNW-01]
hash: a6238350e428
pins: [definition@0.2.0]
refs: [DLG-CMN-04, SCR-KNW-02]
---

E1: Summary | `sio-vault stats` for the period | counts of queries, answered, weak matches and useful feedback; the period picker
E2: Query list | the vault's query log | one row per query with command, text, results, top score, time and feedback; selecting opens SCR-KNW-02
E3: Curator | `sio-vault curation` | dangling links, duplicates and contradictions with counts; read-only here
S1: state no vault: `vault` is not configured → "No vault configured" with the setting that names it
S2: state stale: the vault client failed → banner with the command and Retry (DLG-CMN-04)
I1: entry: Vault in the Library of the sidebar (⇧⌘V)
A1: Figures are announced with their labels
