---
id: UC-SESS-05
title: Stop or end a session
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
persona: [PER-DEV, PER-SOLO, PER-PROTO]
serves: [F-SESS-1]
realizes: [F-SESS-1.UC-2]
satisfies: [F-SESS-1.AC5]
screens: [SCR-SESS-02, SCR-SESS-01, DLG-CMN-04]
source: [SRC-8#quit-warning, SRC-2#UXQ-2]
hash: 77ec3d53d0e7
pins: [definition@0.2.0]
---

G1: End a session on purpose, and never lose one by closing a window.
P1: A session is running or waiting.
T1: The person chooses Stop on a row of Agents, or closes the tab (⌘W), or quits the last app.
S1: Stop asks "Stop Implementer · #41? The agent is working." with Stop, Wait and Cancel (SCR-SESS-02).
S2: The person clicks Stop; the app sends the interrupt the agent understands, then ends the process after a short wait.
S3: The dot turns gray, the tab shows "Ended" and keeps its transcript (SCR-SESS-01).
X1: S1 — closing a tab with a running process → the same question; Closing a tab of an idle session closes it without a question and keeps the transcript.
X2: T1 — quitting the last app with sessions running → the app asks "Quit and stop 2 sessions?" with Quit, Keep running in background (when the core agent is available, UXQ-2) and Cancel.
X3: S2 — the session does not stop → "Did not stop" with Kill and Cancel (DLG-CMN-04).
O1: The session ended on the person's request; its tokens and cost were already recorded by the cost client.
K1: None.
W1: Press Esc or ⌃C in the session's terminal; `/exit`; `sio-delegate` runs stop with `kill` of the run's process listed in `status.json`.
