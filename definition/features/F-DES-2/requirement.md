---
id: F-DES-2
title: Revise by editing and compare
status: active
version: 0.2.0
rev: 0
page: FEAT.DES
slot: features
order: 2
source: [SRC-2#UC-DES-05, SRC-2#UC-DES-04, SRC-2#UXD-23]
requires: [F-DES-1]
hash: eabec2d462cb
---

G1: A designer changes an existing design by editing it, and anyone reviewing sees the change as a comparison against the current design.
C1: A revision of an existing design is a draft of that design, never a copy.
C2: The current and the proposed design are compared side by side, overlaid or as a text difference.
C3: When the current design changed after the draft began, the comparison is three-way.
C4: Revisions are numbered; feedback to the design agent is given in comments or by a full replacement revision.
C5: The designer submits a change; approval belongs to other roles.
AC1: Opening a revision shows the comparison against the current design before anything else (UC-1).
AC2: The comparison offers the three views, and each marks changed elements (UC-1).
AC3: A design whose base moved is flagged and compared three-way (UC-1).
AC4: Submitting a change records it on its issue; the designer cannot approve it (UC-1).
N1: Compare uses `mockitdown` render of both revisions and `vio-docs`/`sio-docs` history.
