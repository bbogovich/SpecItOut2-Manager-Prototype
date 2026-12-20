---
id: DLG-VIBE-02
title: Graduate wizard
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: Sheet
serves: [F-VIBE-6]
satisfies: [F-VIBE-6.AC2, F-VIBE-6.AC3, F-VIBE-6.AC4, F-VIBE-6.AC5, F-VIBE-6.AC6]
uses: [APP-3, PAT-1, PAT-5]
over: SCR-VIBE-04
source: [SRC-4#vibe-graduate]
hash: a4a2711fac06
pins: [definition@0.2.0]
---

E1: Check results | each readiness condition as passing or failing with the reason | a failing row links to the view that fixes it
E2: Known gaps | text per gap the person accepts | Add gap records it; gaps are kept in the decision
E3: Freeze notice | what freezing does | read-only; stops the run first
E4: Targets | layout, project names and implementation kind | federated, consolidated or standalone
E5: Graduate | the final confirmation | records the decision, freezes, creates the SpecItOut projects
S1: state step 2: decision → the person's reason is required before Freeze
S2: state failed after freeze: the new projects were not created → the prototype stays frozen; Retry targets only
I1: entry: Graduate… in the Health view or the prototype menu
I2: Back and Cancel are available until Graduate; after it, only Close
A1: Steps are announced "Step 1 of 5"
