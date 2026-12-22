---
id: SCR-SPEC-03
title: Change set review
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SPEC
kind: View
serves: [F-SPEC-2, F-SPEC-4]
satisfies: [F-SPEC-2.AC1, F-SPEC-2.AC3, F-SPEC-4.AC1, F-SPEC-4.AC3]
uses: [APP-1, PAT-1, PAT-3, SCR-DOC-03]
source: [SRC-2#SCR-SPEC-03, SRC-2#UXD-33]
hash: 17df694d840c
pins: [definition@0.2.0]
refs: [DLG-GATE-01, F-12, SCR-ARC-04, SCR-SPEC-02]
---

E1: Approve change set… | the Specify gate | primary; visible to the Architect only; disabled with the reason while no item is ready; opens the gate sheet (DLG-GATE-01) on the ready items
E2: Item list | the drafted items with kind and state: drafted, reviewed, ready, failing | selecting an item shows its diff; Mark ready is available to the Maintainer on a reviewed item with a clean check
E3: Diff | the base text against the draft for clauses, prose and test cases | changed lines are marked with text signs as well as colour; Edit changes the draft in place; Comment… sends feedback to the spec-author agent
E4: Exclusion notice | the items left out of the decision and why | lists failing or not-ready items; shown only when some are
E5: Evidence | the reviewer's pass, the checker's findings and the items that will become suspect | read-only; chips open the items
S1: state no-changes: nothing drafted yet → "No drafts yet" with Take into drafting (SCR-SPEC-02)
S2: state base-changed: the base moved since the drafts were begun → each affected item shows "Base changed" with Compare three ways and Rebase draft
S3: state applying: apply is running after approval → the list shows each item as applying with the agent's tab
S4: state read-only: the person is not the Architect → Approve change set… is not shown and the reason is in the header
I1: entry: an Inbox row "Approve change set for F-12"; Open change set in SCR-SPEC-02
I2: ⌘↩ opens the gate sheet when E1 is enabled (DLG-GATE-01)
I3: the architect's detail of a feature flagged for review opens in ArchItOut (SCR-ARC-04, APP-7)
A1: A diff line is read as "removed" or "added" before its text; states are read with the item ID
