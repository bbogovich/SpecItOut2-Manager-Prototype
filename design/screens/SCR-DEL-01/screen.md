---
id: SCR-DEL-01
title: Acceptance items
status: active
version: 0.1.2
rev: 3
maturity: draft
area: DEL
kind: View
serves: [F-DEL-1]
satisfies: [F-DEL-1.AC1, F-DEL-1.AC2, F-DEL-1.AC3, F-DEL-1.AC4]
uses: [APP-1, PAT-1, PAT-8]
source: [SRC-2#SCR-TEST-01, SRC-2#UC-TEST-04]
hash: 687efeba5619
pins: [definition@0.2.0]
refs: [DLG-GATE-01, F-10, SCR-TEST-02, UXQ-3]
---

E1: Accept work item… | the Accept gate | primary; disabled with the open or failed items listed on hover; opens the gate sheet (DLG-GATE-01)
E2: Acceptance list | the work item's acceptance items from `sio items status` | each row has the item, its criterion and its state: open, passed, failed (with the bug), waived (with who and why)
E3: Result controls | Pass, Fail and Waive… for the selected item | Fail asks what was observed and files a bug linked to the item; Waive requires a reason
E4: Open build and run | a hand-off to the build and run view of BuildItOut for this item (SCR-TEST-02) | opens that app on the item (APP-7); when it is not installed, shows the steps and the terminal commands (UXQ-3)
S1: state none: the work item has no acceptance items → "No acceptance items" and the criteria they would come from
S2: state complete: every item passed or waived → Accept work item… is enabled
S3: state stale: a refresh failed → banner with the failed command and Retry (PAT-5)
I1: entry: the card's Accept action in the Release view or the Inbox row "Try F-10"
I2: ⌘↩ opens the gate sheet when enabled; 1, 2 and 3 record Pass, Fail and Waive on the selected row
A1: A row is read as "Test case A3, criterion AC3, failed, bug 58"; result controls are labelled buttons
