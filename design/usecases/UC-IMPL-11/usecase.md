---
id: UC-IMPL-11
title: Triage issues and see what to do next
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
persona: [PER-DEV]
serves: [F-IMPL-1]
realizes: [F-IMPL-1.UC-3]
satisfies: [F-IMPL-1.AC1, F-IMPL-1.AC2]
source: [SRC-2#UC-IMPL-11]
actors: [issue-reviewer agent, queue-analyst agent]
screens: [SCR-IMPL-01, DLG-SESS-01]
hash: a02da63fbae4
pins: [definition@0.2.0]
---

G1: Review issues at triage or feedback-provided, and see for each work item the recorded order of the rest: priority, dependencies and waves, with the one next action.
P1: The project has implementation issues.
T1: The person opens BuildItOut; the queue is the Developer's home view (⌘1), or clicks Queue in the view picker.
S1: The queue groups issues by work item; each group header counts its issues by label and shows its next action (SCR-IMPL-01).
S2: Issues at triage or feedback-provided appear first in each group under 'Needs review'.
S3: The person clicks Triage on a group; the start sheet opens for the issue-reviewer agent (sdd-review-issues) over those issues (DLG-SESS-01).
S4: When the agent finishes, each reviewed issue shows the label it set: ready, needs-clarification, diagnosed or spec-gap, with its analysis comment.
S5: The remaining issues are shown in dependency order with priority and wave from the plan; each row shows its next action: Accept batch, Run, Review, Answer, or Wait for #n (SCR-IMPL-01).
S6: The person selects the highlighted next action and takes it (UC-IMPL-02, UC-IMPL-03, UC-IMPL-04, UC-REV-01).
X1: S1 — no implementation issues → 'Nothing to implement'; work items that are spec-ready appear with Decompose (UC-IMPL-01).
X2: S5 — the plan cannot be read → the order falls back to priority then issue number, with a banner naming the failed command (PAT-5).
X3: S5 — the dependencies contain a cycle → the issues in it are flagged and no run is offered for them.
O1: Nothing is written by reading; triage writes the labels and comments the issue-reviewer sets, under the agent's actor.
W1: `sio issues list --label triage`, `--label feedback-provided`, `sio plan`, `sio issues queue`; the sdd-review-issues skill in an agent session.
