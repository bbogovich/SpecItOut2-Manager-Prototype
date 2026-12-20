---
id: UC-DES-07
title: Confirm or revise suspect designs
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DES
persona: [PER-UX]
serves: [F-DES-3]
realizes: [F-DES-3.UC-1]
satisfies: [F-DES-3.AC1, F-DES-3.AC2]
screens: [SCR-DES-01, DLG-TRC-01]
source: [SRC-2#UC-DES-07]
hash: 0fe1bc6a0026
pins: [definition@0.2.0]
---

G1: After a change request is applied, settle every design it puts in doubt.
P1: A definition change was applied and designs cite the changed items.
T1: A suspect badge on a feature in the Features view, or a row in the Inbox (SCR-SHELL-06).
S1: The Features view lists suspect designs with the item each cites and what changed (SCR-DES-01).
S2: For each, the designer clicks Confirm still holds (DLG-TRC-01) or Revise, which opens a draft with the compare (SCR-DES-02).
S3: Confirming records the confirmation; the suspect mark leaves the design (DLG-TRC-01).
X1: S2 — the designer is unsure → Ask the ux-designer agent opens the Prompt view with the changed item cited.
O1: Each suspect is repinned (confirmed) or revised through a change; none remains suspect.
W1: `vio-docs suspects --tier design`; `vio-docs repin <ID> --tier design` to confirm; revise by `vio-docs draft <ID>`.
