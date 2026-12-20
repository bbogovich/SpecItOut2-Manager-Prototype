---
id: UC-DES-05
title: Compare design revisions
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DES
persona: [PER-UX]
serves: [F-DES-2]
realizes: [F-DES-2.UC-1]
satisfies: [F-DES-2.AC1, F-DES-2.AC2, F-DES-2.AC3]
screens: [SCR-DES-02]
source: [SRC-2#UC-DES-05, SRC-2#UXD-23]
hash: 9a08dee43f1c
pins: [definition@0.2.0]
---

G1: See what a proposed design changes against the current one, side by side, overlaid or as a text difference.
P1: A draft or a recorded revision of an existing design exists.
T1: Compare in the Features view, or Opening a revision in the Compare view (⌘3).
S1: The view shows current and proposed side by side with changed elements marked (SCR-DES-02).
S2: The designer switches to Overlay or to Text difference (SCR-DES-02).
S3: When the current design moved after the draft began, the view shows three columns: base, current and proposed (SCR-DES-02).
S4: The designer or the Product Owner steps through the changed elements and comments (DLG-CMN-04).
O1: Nothing is recorded by looking; comments go to the issue.
W1: `mockitdown render` of both revisions; `vio-docs show <ID> --history`; text difference with `git diff` on the draft folder.
