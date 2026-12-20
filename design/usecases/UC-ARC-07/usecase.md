---
id: UC-ARC-07
title: Review the architecture impact summary
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
persona: [PER-ARC]
serves: [F-ARC-2]
realizes: [F-ARC-2.UC-2]
satisfies: [F-ARC-2.AC2, F-ARC-2.AC3]
screens: [SCR-ARC-04]
source: [SRC-2#UC-ARC-07]
hash: e25f120e13c8
pins: [definition@0.2.0]
---

G1: See what the feature changes in the architecture and the data model, whether the architecture stays intact, and how requirements map onto it.
P1: The impact analysis has run for the flagged feature.
T1: The row in the queue, or the Review view (⌘2).
S1: The summary lists the architecture and data-model items added, changed or removed, with a link to each (SCR-ARC-04).
S2: The integrity results list each check as passing or failing (SCR-ARC-04).
S3: The mapping shows each planned requirement against the architecture items it touches (SCR-ARC-04).
S4: Open in the Architecture view shows the detail (SCR-ARC-04).
X1: S1 — the analysis has not run → the view offers Run review (UC-ARC-06).
O1: Nothing is recorded by reading.
W1: `sio-docs show <A-ID>` and `sio-docs changes <from> <to> --tier specification`.
