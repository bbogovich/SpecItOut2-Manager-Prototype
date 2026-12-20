---
id: UC-IMPL-03
title: Run an agent session on an issue
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
persona: [PER-DEV]
serves: [F-IMPL-1]
realizes: [F-IMPL-1.UC-2]
satisfies: [F-IMPL-1.AC2, F-IMPL-1.AC5, F-IMPL-1.AC6, F-IMPL-1.AC7]
source: [SRC-2#UC-IMPL-03]
actors: [implementer agent, tester agent, challenger agent]
screens: [SCR-IMPL-01, DLG-SESS-01, SCR-SESS-01, SCR-SESS-02, SCR-IMPL-02]
flow: FL-IMPL-01
hash: 5874b8b1b2bb
pins: [definition@0.2.0]
---

G1: Have an agent implement one issue in a session of its own: tests first, then the code, then the documents, ending at in-review.
P1: The issue is at ready (a bug may be at diagnosed), its dependencies are finished and it has a planned queue entry.
P2: The project folder is trusted by the CLI session (hasTrustDialogAccepted) or the person will answer the trust prompt in the terminal.
T1: The person clicks Run next on a work item, Run on an issue row, or Start queue (SCR-IMPL-01).
S1: The queue shows the next action for the issue and the work item it belongs to (SCR-IMPL-01).
S2: The app re-checks the gate of the entry: label, dependencies and that no other run holds the issue.
S3: The Start agent session sheet opens with the task 'Implement #41', the project folder as working directory, the implementer agent and its model (DLG-SESS-01).
S4: The person clicks Start; the app dispatches the entry, receives a run id, and starts a new session in the project folder with the issue and run id as its hand-off.
S5: The session opens as a tab in the agent dock and as a row in Sessions; the agent marks the entry in-progress (SCR-SESS-01, SCR-SESS-02).
S6: The agent writes failing tests, implements, makes the tests pass, updates the documents and the ledger, and has the challenger check the change.
S7: The agent finishes the entry as done with the outcome in-review; the issue row shows its new label, the hand-off evidence and the cost so far (SCR-IMPL-01, SCR-IMPL-02).
S8: The inbox gains a review for the work item once every issue of it is at in-review (SCR-SHELL-06).
X1: S2 — a dependency is unfinished or the label does not allow the action → Run is disabled and the hover names the dependency or label.
X2: S4 — the folder is not trusted → the session starts and the sheet shows 'Claude is waiting for you to answer the trust prompt in the terminal'; no prompt text is sent until the person answers it.
X3: S6 — the agent parks a question → the issue goes to needs-clarification, the entry finishes failed with reason clarification, and the row turns amber (UC-IMPL-04).
X4: S6 — the session ends or fails without finishing the entry → the entry is shown as stale or failed with Resume and Open session; nothing is retried automatically (UC-IMPL-05).
X5: S7 — the challenger finds a problem the agent cannot fix → the entry finishes failed and the issue stays at in-progress with the findings in a comment.
O1: A queue entry that passed planned, waiting, in-progress to done; the issue at in-review or implemented; commits that carry the issue trailer; cost records for the session.
K1: The agent never approves; the issue waits for the review gate of the work item (UC-REV-06). Starting one issue never reuses another's session (UXR-IMPL-001).
W1: `sio issues dispatch <id>`, then in the project folder `claude` running the sdd-implement skill with the issue and run ids from the hand-off; the agent calls `sio issues start|finish`.
