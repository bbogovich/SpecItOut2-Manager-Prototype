---
id: SCR-VIBE-03
title: As-built site with changes
status: active
version: 0.1.2
rev: 3
maturity: draft
area: VIBE
kind: View
serves: [F-VIBE-5]
satisfies: [F-VIBE-5.AC1, F-VIBE-5.AC2, F-VIBE-5.AC3, F-VIBE-5.AC4]
uses: [APP-3, SCR-DOC-01, PAT-6, PAT-9]
source: [SRC-4#16, SRC-10#annotations]
hash: 4a4500b65500
pins: [definition@0.2.0]
refs: [DLG-VIBE-03, R-SHOT-004, UXR-VIBE-001, UXR-VIBE-002]
---

E1: Site page | the built page of the chosen tier at the current version | scrolls; blocks and clauses are selectable; changed blocks are highlighted
E2: Changed strip | count and time of the last look | click lists the changed items; Mark all as seen moves the pointer
E3: Prompt about this | the selected item, clause or code line | opens the sheet (DLG-VIBE-03); also ⌥⌘A and the context menu
E4: Changed list | items changed since the last look with the kind of change | click scrolls to the item with the change against the old version
S1: state build failed: `vio-docs build` failed → last good build with a banner and Show log (PAT-5)
S2: state nothing changed: no changes → "Nothing changed since 09:40" and the last three changes
S3: state frozen: graduated → read-only; Prompt about this is not offered (UXR-VIBE-002)
I1: entry: ⌘3, or an ID chip anywhere
I2: Compare versions… picks two versions of a tier and lists the items added, changed and retired
I3: Source files open in a code view with the same Prompt about this action; the code view has no edit action (UXR-VIBE-001)
A1: A changed block is announced as "Changed, clause C2 of R-SHOT-004"
