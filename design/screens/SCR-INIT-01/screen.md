---
id: SCR-INIT-01
title: Initialize wizard and dry run
status: active
version: 0.1.2
rev: 3
maturity: draft
area: INIT
kind: Window
serves: [F-INIT-1, F-INIT-2]
satisfies: [F-INIT-1.AC1, F-INIT-1.AC2, F-INIT-1.AC3, F-INIT-1.AC4, F-INIT-1.AC5, F-INIT-1.AC6, F-INIT-2.AC1, F-INIT-2.AC2]
uses: [PAT-1, PAT-5]
source: [SRC-2#SCR-INIT-01]
hash: 27438d75cecd
pins: [definition@0.2.0]
refs: [DLG-CMN-04, DLG-GATE-01, UC-INIT-02, UC-SET-05]
---

E1: Steps | the wizard's steps: Product and layout, Kind language platform template, Design tier, Plan, Forge | a checkmark for answered steps; click a done step to go back
E2: Answers | name, folder, layout (federated, consolidated, standalone), design tier (yes, no, automatic), implementation kind, language, platform, template | the matching templates are listed with the reason each matches; the command that the answers make is shown below
E3: Plan | the dry run of `sio init` | repositories as groups with branches and the files to be created; warnings first; a warning that is an error disables Confirm
E4: Back | the previous step | recomputes the plan after the answers change
E5: Confirm and apply… | the plan | opens the gate sheet with the plan as evidence (DLG-GATE-01); after the decision the apply runs and shows each repository as it is created
S1: state computing: the dry run is running → the Plan shows a spinner
S2: state error in plan: the dry run reports an error → the Plan shows it in red and Confirm is disabled
S3: state applying: the apply runs → progress per repository; Cancel stops after the current repository and lists what exists
S4: state failed: a step failed → what was created and what not, Retry from this step and Show log (DLG-CMN-04)
S5: state done: all created → 'CallSheet is ready' with Open definition, Open the implementation project and Close; the forge step follows (UC-SET-05)
I1: entry: File > New Product…, Initialize… in the Workspace manager, or New Implementation Project (UC-INIT-02)
I2: Return advances; Esc asks before closing if answers were typed
A1: Each plan group is a labelled list: 'CallSheet-Spec, 2 files, branches main and issues'
