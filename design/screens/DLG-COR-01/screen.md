---
id: DLG-COR-01
title: Diagnosis
status: active
version: 0.1.2
rev: 3
maturity: draft
area: COR
kind: Sheet
serves: [F-COR-1]
satisfies: [F-COR-1.AC2, F-COR-1.AC3]
uses: [PAT-1, PAT-4, APP-2]
source: [SRC-2#DLG-COR-01]
over: SCR-COR-01
hash: edda0f678248
pins: [definition@0.2.0]
refs: [SCR-COR-01]
---

E1: Layer at fault | five choices: code, specification, architecture, design, definition | exactly one; a layer the project has no tier for is disabled with the reason
E2: Analysis | a text field, with Suggest | Suggest has an agent draft layer and analysis, marked as a draft
E3: Requirements | a picker of requirements the bug violates or exposes | at least one is required; chosen ones are chips
E4: Record diagnosis | the primary button | for code adds the analysis and sets diagnosed; for another layer adds the analysis and leaves the bug at triage for the correction
S1: state changed: the bug's label changed meanwhile → the sheet shows the other diagnosis and asks whether to replace it
I1: entry: Diagnose… on a bug at triage (SCR-COR-01); ⌘↩ records when enabled; Esc cancels and keeps the draft
A1: The sheet is read as 'Diagnose bug 58, layer at fault'
