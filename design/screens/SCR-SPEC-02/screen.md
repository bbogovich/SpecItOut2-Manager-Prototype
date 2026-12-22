---
id: SCR-SPEC-02
title: Incoming batches and spec issues
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SPEC
kind: View
serves: [F-SPEC-1]
satisfies: [F-SPEC-1.AC1, F-SPEC-1.AC2, F-SPEC-1.AC3]
uses: [APP-1, PAT-4]
source: [SRC-2#SCR-SPEC-02]
hash: 2d1cdd4093b8
pins: [definition@0.2.0]
refs: [DLG-SESS-01, F-12, SCR-SPEC-01, SCR-SPEC-03]
---

E1: Batches | requirements pushed from the definition, grouped by the work item they serve | each row shows the work item, requirement count, definition version, age and state: ready to draft, drafting, held for architect
E2: Other incoming | clarifications, corrections, proposed test cases and page-split proposals filed in the specification | each row shows type, citation, author and state; a row opens its detail
E3: Take into drafting | starts the spec-author agent on the selected batch | primary; disabled with the reason for a batch held for architect review or already drafting
S1: state empty: nothing incoming → "No incoming requirements" and the current specification version
S2: state held: a batch awaits the architect → the row says "held for architect" and the inspector names what is missing
S3: state stale: a refresh failed → banner naming the failed command with Retry (PAT-5)
I1: entry: Specify in the view picker (⌘2), the Incoming list is the Maintainer's home
I2: Take into drafting starts an agent session (DLG-SESS-01) and, when it finishes, the batch's change set opens in SCR-SPEC-03
I3: a row's ID chip opens the issue; a clarification row opens the annotation's page (SCR-SPEC-01)
A1: A row is read as "Batch for F-12, four requirements from definition 0.4.0, ready to draft"
