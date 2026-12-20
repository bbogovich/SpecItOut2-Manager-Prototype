---
id: UC-IMPL-04
title: Answer a clarification question
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
persona: [PER-DEV]
serves: [F-IMPL-2]
realizes: [F-IMPL-2.UC-1]
satisfies: [F-IMPL-2.AC2, F-IMPL-2.AC3]
source: [SRC-2#UC-IMPL-04]
actors: [implementer agent, issue-reviewer agent]
screens: [SCR-IMPL-01, DLG-IMPL-02, SCR-SESS-02]
hash: a24e566b77b4
pins: [definition@0.2.0]
---

G1: Answer a question an agent parked on an issue so that the issue returns to review and then to the queue.
P1: An issue is at needs-clarification and its queue entry has finished failed with reason clarification.
T1: The person clicks an amber Answer… on the issue's row in the queue (SCR-IMPL-01), opens the matching inbox row (SCR-SHELL-06), or answers from the waiting session (SCR-SESS-02).
S1: The sheet opens (DLG-IMPL-02) with the agent's question, the requirements it cites as chips, and the issue's body.
S2: The person writes the answer; Send answer is enabled when the text is not empty.
S3: The person clicks Send answer; the app adds the answer as a comment under the person's alias and role.
S4: The app sets the label feedback-provided.
S5: The sheet closes; the row shows 'Review next' with a button that starts the issue-reviewer agent (sdd-review-issues) through the start sheet (DLG-SESS-01).
S6: The issue-reviewer returns the issue to ready; the person then plans it again (UC-IMPL-02 or the row's Plan action).
X1: S3 — the issue is no longer at needs-clarification, or a newer answer exists → the sheet shows what changed and the answer in place; the person decides whether to send (PAT-9).
X2: S1 — the question came from a delegated run, not an issue → the answer goes to the run (UC-IMPL-12).
X3: S3 — the command fails → PAT-5 banner; the typed answer is kept.
O1: A comment 'human:<alias>, Developer' with the answer and the label feedback-provided; the entry history shows the failed entry and, later, the new planned entry.
K1: Answering is a human act; an agent's comment never clears the label.
W1: `sio issues comment <id> --body-file answer.md --actor human:<alias>`, `sio issues label <id> --set feedback-provided`, then sdd-review-issues, then `sio issues enqueue --action implement --plan <id>`.
