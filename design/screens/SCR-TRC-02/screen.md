---
id: SCR-TRC-02
title: Gaps and suspects
status: active
version: 0.1.2
rev: 2
maturity: draft
area: TRC
kind: View
serves: [F-TRC-2]
satisfies: [F-TRC-2.AC1, F-TRC-2.AC2, F-TRC-2.AC3]
uses: [PAT-1, PAT-9, APP-6]
source: [SRC-2#SCR-TRC-02]
hash: 8f9a357af014
pins: [definition@0.2.0]
refs: [DLG-CMN-04, DLG-TRC-01]
---

E1: Mode | suspects and gaps with counts | the segmented control switches the list
E2: Suspect list | the plugin's suspects | each row shows the item, the upstream item that changed, versions pinned and now, and the owner; selecting shows the comparison in the inspector
E3: Gap list | requirements without tests, features without designs, issues without a governing requirement | each row shows the item, the lack, the owner and age; Accept gap records a reason
E4: Inspector | the selected row's upstream change | Confirm… opens DLG-TRC-01; Revise… opens the item in its owning app (APP-7)
S1: state none: no suspects or gaps → "Nothing is suspect" or "Every requirement has a test case" with the date checked
S2: state stale: the check failed → banner with the failed command, Retry and Show log (DLG-CMN-04)
I1: entry: Trace, Suspects or Gaps; a suspect row of the Inbox
I2: ⌘↩ opens Confirm… on the selected suspect (DLG-TRC-01)
A1: Rows are read as "Suspect, use case DEF 05, cites feature 12, changed in 0.4.0, owner Product Owner"
