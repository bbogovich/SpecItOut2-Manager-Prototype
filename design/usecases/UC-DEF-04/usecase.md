---
id: UC-DEF-04
title: Approve a feature
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
serves: [F-DEF-2]
realizes: [F-DEF-2.UC-3]
satisfies: [F-DEF-2.AC2, F-DEF-2.AC3, F-DEF-2.AC4, F-DEF-2.AC5]
screens: [SCR-DEF-02, DLG-GATE-01, SCR-SHELL-06]
flow: FL-DEF-01
source: [SRC-2#UC-DEF-04]
hash: 40bfe67a3b41
pins: [definition@0.2.0]
---

G1: Decide the Define gate: approve the feature so that it becomes defined and its wording changes only by a change request.
P1: The feature is at ready, with the reviewer's pass, and has no unanswered clarification marker.
P2: The person acts as Product Owner and owns the feature.
T1: The person presses Approve… in the feature detail (⌘↩), or ⌘↩ on the Inbox row (SCR-DEF-02, SCR-SHELL-06).
S1: The gate sheet opens (DLG-GATE-01) listing the evidence: the draft, the reviewer's pass, the checker's result for the working branch, and the consequences of approval.
S2: For a feature with no earlier version the consequences read "Becomes defined. Design issues will be filed for N user-interface items."
S3: The person chooses Approve; the app labels the issue approved with `--actor human:<alias>` and records the acting role.
S4: The app queues the apply entry for the issue; the agent applies the change set and the definition version moves; the issue is labelled applied and then closed (SCR-SESS-01).
S5: The app runs the hand-off, which files one design issue for each changed user-interface item and one specification issue for each requirement-bearing item of the definition's targets.
S6: The card moves to Designing or Specifying by derivation; it is never moved by the app (SCR-DEF-01).
X1: S1 — the evidence is incomplete (marker unanswered, check failing) → Approve is disabled and a hover says what is missing (PAT-1).
X2: S3 — the person chooses Request changes with a reason → the issue is labelled feedback-provided and the agent redrafts (UC-DEF-03).
X3: S3 — the person chooses Reject with a reason → the issue is closed as not planned with the reason as a comment.
X4: S4 — `sio change apply` fails (merge conflict) → the issue stays approved, the agent's tab shows the failure and the Inbox shows "Apply failed" with the log (PAT-5).
X5: S5 — the hand-off would write to a project that is not in the workspace → the app shows the dry-run output and the project to add; nothing is filed.
O1: The issue carries approved by `human:<alias>` with the acting role; the definition version is raised by the chosen bump; a change record exists in the feature's folder; design and specification issues exist, stamped with the definition version.
K1: The Define gate. Only the owning Product Owner decides it; evidence required: the draft, the reviewer's pass, no unanswered markers. An agent can never set approved (UXR-GEN-003).
W1: `sio issues label N --set approved --actor human:ana`, then `sio issues enqueue --action apply N` and the skill sdd-apply (or `sio change apply N --bump minor --summary "…"`), then `sio handoff --to ../CallSheet-Spec --tier definition` as a dry run and again with `--file`.
