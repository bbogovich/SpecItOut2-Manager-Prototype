---
id: SCR-DES-02
title: Revision compare
status: active
version: 0.1.2
rev: 3
maturity: draft
area: DES
kind: View
serves: [F-DES-2]
satisfies: [F-DES-2.AC1, F-DES-2.AC2, F-DES-2.AC3, F-DES-2.AC4]
uses: [APP-4, PAT-3, PAT-9]
source: [SRC-2#SCR-DES-02]
hash: 876025912a84
pins: [definition@0.2.0]
refs: [DLG-CMN-04]
---

E1: Mode | side by side, overlay or text difference | one at a time; the choice is remembered
E2: Compared designs | the current and the proposed design rendered from mockitdown | changed elements are marked; selecting one shows its clauses
E3: Base moved | notice that the current design changed after the draft began | switches to three columns: base, current, proposed
E4: Submit change | records the draft as a change on its issue | disabled until the check passes; the designer cannot approve
E5: Revisions | numbered revisions and the changed counts | selecting one compares it
I1: entry: Compare with current in the Features view, or ⌘3
I2: Comments go to the issue (DLG-CMN-04)
A1: Changed elements are announced "Added: affected crew"
