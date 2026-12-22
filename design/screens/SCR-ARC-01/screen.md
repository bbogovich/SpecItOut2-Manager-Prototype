---
id: SCR-ARC-01
title: Architect queue
status: active
version: 0.1.2
rev: 2
maturity: draft
area: ARC
kind: View
serves: [F-ARC-1, F-ARC-3]
satisfies: [F-ARC-1.AC1, F-ARC-3.AC3]
uses: [APP-5, APP-6, SCR-SHELL-06]
source: [SRC-2#SCR-ARC-01]
hash: 8c77daf06599
pins: [definition@0.2.0]
refs: [DLG-ARC-04, SCR-ARC-02, SCR-ARC-04, SCR-CALL-02]
---

E1: Queue | designs awaiting a verdict, features to evaluate, features awaiting architect review, spec-ready items and architecture items | grouped by kind, oldest first; a review row shows whether the impact analysis has run and how many specification issues are pending
E2: Evidence inspector | the selected row's item, report and the action it needs | the primary action is Give verdict…, Review, Declare spec-ready or Open in SpecItOut
E3: Ownership note | decisions that belong to other roles | Product Owner gates open in SpecItOut
S1: state empty: nothing waits → "Nothing waits on you as Architect" and what agents are doing
I1: entry: ⌘1; the home view of ArchItOut after the Inbox
I2: Return opens the owning screen (SCR-ARC-02, SCR-ARC-04 or DLG-ARC-04)
A1: Rows are read as "Verdict, SCR-CALL-02, design, waiting one day"
