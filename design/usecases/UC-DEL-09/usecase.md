---
id: UC-DEL-09
title: Accept a work item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
persona: [PER-PO]
serves: [F-DEL-1]
realizes: [F-DEL-1.UC-2]
satisfies: [F-DEL-1.AC3]
screens: [SCR-DEL-01, DLG-GATE-01]
source: [SRC-2#UC-TEST-05]
hash: e9cc60f689b3
pins: [definition@0.2.0]
---

G1: Accept a work item once every acceptance item has passed or been waived and its verification items are resolved.
P1: Every acceptance item of the work item is passed or waived; no linked bug is open.
T1: The person presses Accept work item… in the acceptance list (⌘↩) or on the Inbox row "Accept F-12".
S1: The gate sheet opens (DLG-GATE-01) listing the acceptance items with results and waiver reasons, the verification items and their results, and the linked bugs and their state.
S2: The sheet states the consequence: the work item becomes accepted and is offered to the next release candidate.
S3: The person chooses Accept; the app runs `sio items accept` for the work item with `--actor human:<alias>` and the acting role.
S4: The card moves to Accepted and delivered by derivation (SCR-DEF-01).
X1: S1 — an item is open or failed → Accept is disabled and the sheet lists them.
X2: S3 — the person chooses Request changes → the work item stays unaccepted and the person is returned to the list with a comment.
O1: The acceptance is recorded with the person, the role and the result summary.
K1: The Accept gate. The Product Owner only; evidence: every acceptance item passed or waived with a reason, verification items resolved.
W1: `sio items accept --work-item F-12 --actor human:ana`.
