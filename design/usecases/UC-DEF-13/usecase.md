---
id: UC-DEF-13
title: Follow progress on the feature board
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
serves: [F-DEF-3]
realizes: [F-DEF-3.UC-1, F-DEF-3.UC-2]
satisfies: [F-DEF-3.AC1, F-DEF-3.AC2, F-DEF-3.AC3, F-DEF-3.AC4, F-DEF-3.AC5]
screens: [SCR-DEF-01, SCR-DEF-02]
source: [SRC-2#UC-DEF-13, SRC-2#UXD-19]
hash: 98b8b9868ab4
pins: [definition@0.2.0]
---

G1: See every work item in its derived stage, with blocked, suspect, split and on-hold overlays.
P1: A definition project is open.
T1: The person opens the Define view (⌘1) of SpecItOut, which is the product owner's home.
S1: The board shows six columns New, Defined, Designing, Specifying, Implementing and testing, Accepted and delivered, each card an ID chip, a title and its overlays (SCR-DEF-01).
S2: The person filters by priority, release or overlay, and searches by ID or title.
S3: The person selects a card; the inspector shows why it is in its column: the label, queue entry or commit that put it there and the next thing that moves it (SCR-SHELL-04).
S4: The person presses Return to open the feature detail (SCR-DEF-02).
S5: The person tries to drag a card to another column; the card springs back and a notice says "Status follows the work. This card moves when its issue changes."
X1: S1 — nothing is filed yet → the board shows "No features yet" with New feature….
X2: S1 — a refresh fails → a banner names the failed command with Retry and Show log (PAT-5).
X3: S3 — an item is blocked → the inspector names the blocking item as a chip that opens it.
O1: Nothing is written.
K1: None.
W1: `sio issues list --type feature --state open` and `sio issues list --type change-request` in the definition project, `sio issues show N`, `sio issues queue`.
