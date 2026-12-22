---
id: DLG-TEST-01
title: File bug
status: active
version: 0.1.2
rev: 3
maturity: draft
area: TEST
kind: Sheet
serves: [F-TEST-2]
satisfies: [F-TEST-2.AC1, F-TEST-2.AC2, F-TEST-2.AC3]
uses: [PAT-1, PAT-4, APP-2]
source: [SRC-2#DLG-TEST-01]
over: SCR-TEST-02
hash: 604e3c03cdda
pins: [definition@0.2.0]
refs: [R-CAL-004, SCR-TEST-02]
---

E1: Title and priority | prefilled from the item and the first line of the observation | editable
E2: Report | steps, expected and observed results | prefilled from the item and the run; editable
E3: Inherited references | item, work item, requirement, test case and build | chips, not editable; absent for an exploratory bug
E4: Evidence | the run's evidence | each file can be unticked
E5: File bug | the primary button | records the failed result and files the bug at triage in one step
S1: state existing: an open bug exists for the item → the sheet offers 'Add to #58' instead
I1: entry: Fail and file bug… in the run view (SCR-TEST-02), or File bug in Verify without an item; ⌘↩ files; Esc cancels
A1: The sheet is read as 'File bug from item V-7, requirement R-CAL-004'
