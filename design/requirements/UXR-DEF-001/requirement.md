---
id: UXR-DEF-001
title: A board card's column is derived
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
serves: [F-DEF-3]
applies_to: [SCR-DEF-01]
source: [SRC-2#UXD-19, SRC-2#SCR-DEF-01]
hash: b7cbacfb711f
pins: [definition@0.2.0]
---

C1: A board card's column MUST be derived from the item's labels, queue entries and commits and MUST NOT be settable by dragging or by any control.
C2: A drag of a card to another column MUST end with the card back in its column and a notice that states why.
C3: Every state change a person can make (hold, withdraw, approve) MUST be made through the action that records it, never through the card's position.
V1: Drag a card across columns: it returns, and the notice is shown; nothing is written (check the issue store for no new commit).
V2: Change an item's label with `sio issues label` and see its card move within five seconds without a manual refresh.
