---
id: UC-INIT-06
title: Set or move a pin between tiers
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
persona: [PER-DEV]
serves: [F-INIT-2]
realizes: [F-INIT-2.UC-2]
satisfies: [F-INIT-2.AC3, F-INIT-2.AC4, F-INIT-2.AC5]
screens: [SCR-SET-04]
source: [SRC-2#UC-INIT-06]
hash: a3c2e10122cb
pins: [definition@0.2.0]
---

G1: Pin an implementation to a specification version, or a specification to a definition version, and move the pin knowing its effect.
P1: The project has an upstream tier with at least one released version.
T1: The person opens Project settings and the Pins section, or clicks the pin badge in the sidebar (SCR-SET-04).
S1: Pins lists each upstream tier with the pinned version and the latest released version (SCR-SET-04).
S2: The person chooses a new version from the list (SCR-SET-04).
S3: The sheet shows the change between the two versions as a list of changed items, and the number of items of this project that cite changed text and would become suspect (SCR-SET-04).
S4: The person clicks Move pin; the pin is written and the change is committed with the acting alias (SCR-SET-04).
S5: The sheet offers Show suspects, which opens the suspects of the project (SCR-TRC-03).
X1: S2 — the chosen version is older than the pin → the sheet warns that this moves backwards and asks for confirmation.
X2: S4 — the project has uncommitted changes → the sheet says so and does not write.
X3: S3 — the diff cannot be computed → the failing command is shown (DLG-CMN-04).
O1: The pin names the chosen upstream version; the suspect count is known; the move is recorded.
W1: `sio-docs repin --all --tier specification` in the project (UXQ-1 notes there is no `sio pin set`); `sio-docs suspects` lists what became suspect.
