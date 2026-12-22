---
id: SCR-DES-01
title: Feature design workspace
status: active
version: 0.1.2
rev: 2
maturity: draft
area: DES
kind: View
serves: [F-DES-1, F-DES-3]
satisfies: [F-DES-1.AC1, F-DES-1.AC2, F-DES-1.AC3, F-DES-1.AC4, F-DES-3.AC1]
uses: [APP-4, APP-6, PAT-3]
source: [SRC-2#SCR-DES-01, SRC-6#s11]
hash: 1b53b7ca8857
pins: [definition@0.2.0]
refs: [DLG-DES-01, DLG-DES-02, DLG-TRC-01, SCR-CALL-02, SCR-DES-02]
---

E1: Features | features of the definition with the count of designs and pending issues | one feature selected at a time; a suspect badge when a design is suspect
E2: Criteria | the selected feature's acceptance criteria | read-only
E3: Designs | the feature's design items with maturity and version | a draft shows the owner; Compare opens SCR-DES-02; double-click opens the Canvas view
E4: Pending issues | design issues at ready for the feature | click opens the issue; New design… files a new one (DLG-DES-01)
E5: Item inspector | the selected design, its draft state, and the three ways to open it | Open on the canvas, Prompt or Source; Compare with current
S1: state suspect: a design cites a changed item → a mark with the item and Confirm or Revise (DLG-TRC-01)
S2: state draft by another session: → the owner is named; the item opens read-only (PAT-2)
I1: entry: ⌘1, the item's deep link `mockitout://open?project=…&id=…&issue=…` or Open in MockItOut (DLG-DES-02)
I2: Edits are drafts; Submit change records a change on the issue (`sio change start|record|apply`)
A1: Designs are read as "Screen SCR-CALL-02, draft by you"
