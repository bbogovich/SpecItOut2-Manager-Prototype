---
id: UC-DEF-01
title: Capture a new feature idea
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
actors: [definition-author agent; definition-reviewer agent]
serves: [F-DEF-1]
realizes: [F-DEF-1.UC-1]
satisfies: [F-DEF-1.AC1, F-DEF-1.AC4]
screens: [DLG-DEF-01, SCR-DEF-01, SCR-SESS-01]
flow: FL-DEF-01
source: [SRC-2#UC-DEF-01]
hash: 581f16a958dc
pins: [definition@0.2.0]
---

G1: File a proposed feature from a short brief and have an agent draft its criteria, goal-level use cases and personas.
P1: A definition project is open in the workspace and the person acts as Product Owner of it.
P2: The definition has an issues store that can be reached (a forge that is offline files locally and syncs later).
T1: The person chooses New feature… in the board's toolbar (⌘N in the Define view) or Capture from the Inbox's empty-state suggestion.
S1: The New feature sheet opens (DLG-DEF-01) with a Title, a Brief, a Priority and the personas the product already has.
S2: The person writes the brief in plain words and chooses a priority; Title is suggested from the first sentence and can be changed.
S3: The person presses File feature. The app creates a definition issue of type feature at triage with the brief quoted verbatim, and closes the sheet (SCR-DEF-01).
S4: The new work item appears in the New column with the pill drafting (SCR-DEF-01).
S5: The app starts the definition-author agent for the issue in an agent session; its tab opens in the dock and shows the skill sdd-define running (SCR-SESS-01).
S6: The agent drafts criteria, goal-level use cases and personas on a working branch of the definition and records them (`sio change start`, `sio change record`); the definition-reviewer agent then adds its findings as a comment.
S7: When the reviewer has finished, the agent labels the issue ready; the item enters the person's Inbox as "Review feature F-12" (SCR-SHELL-06).
X1: S3 — `sio issues create` fails (store locked, forge offline) → the sheet stays open with the failed command and Retry; nothing is filed and the brief is kept (PAT-5).
X2: S3 — the title matches an existing feature → the sheet shows the feature and asks whether to file a change request instead (UC-DEF-05).
X3: S6 — the agent has a question it cannot settle → it comments the question, labels the issue needs-clarification and the item shows in the Inbox as a question (UC-DEF-15).
X4: S5 — Claude is not yet trusted in the project folder → the dock shows that the session waits for the person to answer in the terminal and sends no prompt (the global rule on trust).
O1: A definition issue of type feature exists at triage, then ready, with the brief verbatim in its body, the owner as author and the draft on a working branch; no label approved has been set.
O2: The filing is attributed `human:<alias>`; the agent's work is attributed `agent:definition-author` and `agent:definition-reviewer`.
K1: No gate yet; the Define gate is decided in UC-DEF-04.
W1: In the definition project: `sio issues create --type feature --title "…" --body-file brief.md --priority medium --actor human:ana`, then the skill sdd-define in a Claude session; `sio issues list --label ready --type feature` shows what is waiting.
