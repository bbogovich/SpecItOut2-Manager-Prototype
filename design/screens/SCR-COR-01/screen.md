---
id: SCR-COR-01
title: Bug triage and diagnosis
status: active
version: 0.1.2
rev: 3
maturity: draft
area: COR
kind: View
serves: [F-COR-1, F-COR-2, F-TEST-2]
satisfies: [F-COR-1.AC1, F-COR-1.AC2, F-COR-1.AC3, F-COR-2.AC1]
uses: [PAT-4, PAT-9, APP-2]
source: [SRC-2#SCR-COR-01]
hash: fd9bf8e83a43
pins: [definition@0.2.0]
refs: [DLG-COR-01, DLG-GATE-01]
---

E1: Bug list | bugs of the project grouped by label: triage, diagnosed, spec-gap, ready | row shows number, title, priority, age and the item that found it; the bug that needs the person is first
E2: Bug detail | the bug's report, evidence and inherited trace | trace chips open the item, requirement and test case; the evidence opens full size
E3: Triage controls | priority and work item of the selected bug | Confirm and Reject…; a bug found outside any item may keep the work item empty
E4: Diagnosis | the recorded layer, analysis and requirements, or an empty state | shows layer pill and the correction chip when one was filed
E5: Next action | derived from the bug's label | Triage with agent, Diagnose…, Raise correction…, Make ready or Approve fix…
S1: state empty: no open bugs → 'No bugs to triage'
S2: state spec-gap: the bug waits for a correction → E4 shows the correction and its state; the next action is 'Waiting for correction'
I1: entry: Bugs in the view picker (⌘5), or the inbox row 'Triage bug' (APP-7)
I2: Diagnose… opens DLG-COR-01; Approve fix… opens DLG-GATE-01
A1: A row is read as 'Bug 58, call times are lost after midnight, high, triage, found by item V-7'
