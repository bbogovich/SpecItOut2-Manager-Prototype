---
id: UC-TRC-04
title: Confirm or clear suspects
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
persona: [PER-UX, PER-SM, PER-ARC, PER-DEV]
serves: [F-TRC-2]
realizes: [F-TRC-2.UC-2]
satisfies: [F-TRC-2.AC2, F-TRC-2.AC3, F-TRC-2.AC4]
screens: [SCR-TRC-02, DLG-TRC-01]
source: [SRC-2#UC-TRC-04, SRC-2#UC-DES-07]
hash: 98588fa86947
pins: [definition@0.2.0]
---

G1: For each item an upstream change made suspect, decide it still holds or must change, and leave the reason.
P1: One or more items I own are suspect.
T1: The inbox shows "Suspect: UC-DEF-05" or the person opens Trace, Suspects (SCR-TRC-02).
S1: The Suspects list shows each suspect item with the upstream item that changed, the version pinned and the version now, grouped by owner (SCR-TRC-02).
S2: The person selects a suspect; the inspector shows the upstream change as a comparison and the suspect's cited clauses.
S3: The person clicks Confirm… ; the sheet asks for the reason in a sentence and shows "This repins UC-DEF-05 to definition 0.4.0" (DLG-TRC-01).
S4: The person clicks Confirm; the item leaves the list.
S5: Or the person clicks Revise… ; the item opens in its owning app to be drafted and changed (APP-7).
X1: S3 — the person is not the owner → Confirm is offered with "Acting as Product Owner"; recorded with the role.
X2: S4 — the plugin command fails → the sheet stays open with the error (DLG-CMN-04).
X3: S1 — an agent proposed that the suspect still holds → its proposal is shown as a hint in the inspector; Confirm is still the person's.
O1: Confirm runs the repin and records the reason on the item's issue with `--actor human:<alias>`, the acting role and the date.
K1: Only a person confirms; no agent command repins (F-TRC-2.AC4).
W1: `sio-docs suspects --json`; `sio-docs repin UC-DEF-05` and, after the reason is posted as a comment `sio issues comment <n> --body "…"`.
