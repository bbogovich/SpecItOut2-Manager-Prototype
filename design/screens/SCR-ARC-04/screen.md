---
id: SCR-ARC-04
title: Architect review
status: active
version: 0.1.2
rev: 3
maturity: draft
area: ARC
kind: View
serves: [F-ARC-2]
satisfies: [F-ARC-2.AC1, F-ARC-2.AC2, F-ARC-2.AC3, F-ARC-2.AC4]
uses: [APP-5, PAT-1, PAT-2]
source: [SRC-2#SCR-ARC-04]
hash: 9be685a664b3
pins: [definition@0.2.0]
refs: [DLG-ARC-03, DLG-GATE-01, UXQ-1]
---

E1: Impact summary | architecture and data-model items added, changed or removed by the feature | each links to the Architecture view
E2: Integrity results | each check as passing or failing | a failing check is listed with its rule
E3: Requirement mapping | each planned requirement mapped to the architecture items it touches | read-only; a requirement mapped to nothing is marked
E4: Approve requirements… | opens the gate sheet (DLG-GATE-01) | disabled until the analysis has run; Send feedback… opens DLG-ARC-03
E5: Parent issue | the flagged feature's parent issue and its requirement sub-issues | needs a client command not yet in the plugins (UXQ-1)
S1: state not run: no analysis → the summary is empty with Run review
S2: state running: the review session is working → progress and the dock tab (PAT-2)
I1: entry: Review in the queue (⌘2)
A1: Checks are read with their result first
