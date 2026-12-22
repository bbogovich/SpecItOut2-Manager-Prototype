---
id: DLG-TRC-01
title: Confirm suspect
status: active
version: 0.1.2
rev: 3
maturity: draft
area: TRC
kind: Sheet
serves: [F-TRC-2]
satisfies: [F-TRC-2.AC3, F-TRC-2.AC4]
uses: [PAT-1]
over: SCR-TRC-02
source: [SRC-2#DLG-TRC-01]
hash: 341b5bd619e8
pins: [definition@0.2.0]
refs: [DLG-CMN-04, SCR-TRC-02]
---

E1: Suspect | the item, the upstream item that changed and the clause | read-only chips with versions
E2: Reason | the person's sentence | required; becomes the comment on the item's issue
E3: Effect | the repin that will run and where the reason is posted | read-only text naming the acting role and alias
E4: Confirm | reason and effect | runs the repin and posts the reason; disabled until the reason is not empty
S1: state failed: the plugin command failed → the sheet stays with the error (DLG-CMN-04)
I1: entry: Confirm… on a suspect (SCR-TRC-02), or in the owning app's item view
I2: ⌘↩ confirms; Esc cancels
