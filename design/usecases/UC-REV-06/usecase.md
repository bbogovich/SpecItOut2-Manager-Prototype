---
id: UC-REV-06
title: Approve the work-item review
status: active
version: 0.1.0
rev: 0
maturity: draft
area: REV
persona: [PER-DEV]
serves: [F-REV-1]
realizes: [F-REV-1.UC-2]
satisfies: [F-REV-1.AC4, F-REV-1.AC5]
source: [SRC-2#UC-REV-06]
actors: [PER-ARC, challenger agent]
screens: [SCR-REV-01, DLG-GATE-01, DLG-REV-01]
flow: FL-IMPL-01
hash: 74aaf1d7ab48
pins: [definition@0.2.0]
---

G1: Approve the review of a work item so that it merges to main, bound to the exact tree that was reviewed.
P1: The person holds the reviewer role (Developer or Architect) and every node of the change map is read.
P2: No correction requested from this review is open.
T1: The person clicks Approve review… in the change map (SCR-REV-01) or presses ⌘↩ with the work item selected.
S1: The gate sheet opens (DLG-GATE-01) with the evidence: the reviewed tree hash, nodes read, untraced changes, open findings, the challenger's result and the checks.
S2: The sheet states the consequence: 'Approves 4 issues of F-12; the work item can merge to main when its tree equals the reviewed hash'.
S3: The person clicks Approve.
S4: The app compares the work item's current tree with the reviewed hash; they are equal.
S5: The app sets approved on each in-review issue of the work item under the person's actor and adds a comment with the reviewed tree hash.
S6: The sheet closes; the work item shows 'Approved, merge next' and a button that starts sdd-verify through the start sheet (DLG-SESS-01).
S7: sdd-verify merges the work item when the merged tree matches the reviewed hash, and sets verified; the issues move to Verify (SCR-TEST-01).
X1: S4 — the tree differs from the reviewed hash → Approve is disabled and the sheet says 'Changed since you read it: 3 files'; the person reviews the delta (UC-REV-05).
X2: S3 — the person clicks Request changes instead → the correction sheet opens (DLG-REV-01); no label changes.
X3: S5 — one issue is no longer at in-review → the sheet lists it; the others are approved only after the person confirms the list.
X4: S7 — the merge conflicts or the merged tree differs → sdd-verify stops and reports; the issues stay approved and the work item shows the conflict.
O1: Each issue is approved by `human:<alias>` with the role, and carries the reviewed tree hash in a comment; the decision leaves every inbox.
K1: Reviewer gate of the Implement stage. An agent's command cannot set approved. The preset fast-track batches this approval per work item, which is the default here (UXR-REV-001).
W1: `sio issues label <id> --set approved --actor human:<alias>` for each issue, with a comment naming the reviewed tree; then sdd-verify merges and sets verified.
