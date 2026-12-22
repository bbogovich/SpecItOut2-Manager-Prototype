---
id: SCR-TEST-02
title: Item run
status: active
version: 0.1.2
rev: 2
maturity: draft
area: TEST
kind: View
serves: [F-TEST-1, F-TEST-2]
satisfies: [F-TEST-1.AC1, F-TEST-1.AC2]
uses: [PAT-2, PAT-4, APP-2]
source: [SRC-2#SCR-TEST-02]
hash: 0e6c65292167
pins: [definition@0.2.0]
refs: [DLG-SESS-01, DLG-TEST-01, SCR-TEST-01]
---

E1: Item header | the verification item: ID, title, work item, requirement, test case and state | the build under test is shown with its commit
E2: Steps | the item's numbered steps | each can be ticked as done; ticks are kept as a local draft
E3: Expected and observed | the item's expected result and the person's observed text | observed is a text field; both are recorded with the result
E4: Evidence | files attached to this run | drop files, paste screenshots; each shows name, size and a preview; a failed item shows the evidence of earlier runs separately
E5: Result | Pass, Fail and Skip | Pass needs observed text and evidence; Pass on a failed item needs new evidence; Fail opens the bug sheet (DLG-TEST-01)
S1: state no build: no build of the work item is available → banner with how to build it; the item is Blocked
S2: state replaced: the item was replaced while open → banner with the new item (PAT-9)
I1: entry: Return on an item in Test items (SCR-TEST-01), or the inbox row 'Run item' (APP-7)
I2: ⌘↩ records the chosen result; Run with agent starts the tester agent for items that are not manual-only (DLG-SESS-01)
A1: Steps are read as 'Step 3 of 5, open the call-time grid, not done'; Pass and Fail state their enabling condition when disabled
