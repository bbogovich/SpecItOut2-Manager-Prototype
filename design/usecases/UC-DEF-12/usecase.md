---
id: UC-DEF-12
title: Withdraw a work item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
actors: [PER-DEV (told of merged code)]
serves: [F-DEF-4]
realizes: [F-DEF-4.UC-2]
satisfies: [F-DEF-4.AC3, F-DEF-4.AC4]
screens: [DLG-DEF-03, DLG-CMN-03]
source: [SRC-2#UC-DEF-12]
hash: 273920a24704
pins: [definition@0.2.0]
---

G1: Withdraw a work item; downstream issues close as not planned and merged code is reported to the developer.
P1: The work item is not delivered.
T1: The person chooses Withdraw… in the card's context menu or in the Item menu of its detail.
S1: The Hold or withdraw sheet opens on Withdraw (DLG-DEF-03) with the reason field required.
S2: The sheet lists the consequences: the downstream issues that will close as not planned, and any change already merged, each with its repository and commit.
S3: The person presses Withdraw…; a confirmation names the count of issues and merged changes (DLG-CMN-03); the person confirms.
S4: The app closes the definition issue and each downstream issue with `sio issues close --reason not_planned` and a comment citing the withdrawal; the card leaves the board.
S5: For merged changes the app files a comment on the developer's implementation issue and puts a note in the developer's Inbox: "F-12 withdrawn; merged code remains".
X1: S4 — a downstream issue is locked by a running queue entry → the app cancels the entry first (`sio issues cancel`) after the person confirms.
X2: S2 — nothing is downstream → the consequences read "No issues depend on this item".
O1: The issues are closed not_planned with the reason and acting role; the item is reported as withdrawn in release notes if it had been planned for a release.
K1: Confirmation, not a gate.
W1: `sio issues cancel`, `sio issues close N --reason not_planned --actor human:ana` for each issue the item owns. A single withdraw command needs a client command not yet in the plugins (UXQ-1).
