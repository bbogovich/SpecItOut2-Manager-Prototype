---
id: UC-SESS-03
title: Answer an agent that waits for you
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
persona: [PER-DEV, PER-SOLO, PER-PROTO]
actors: [implementer agent]
serves: [F-SESS-3]
realizes: [F-SESS-3.UC-1, F-SESS-3.UC-2]
satisfies: [F-SESS-3.AC1, F-SESS-3.AC2, F-SESS-3.AC3, F-SESS-3.AC4, F-SESS-3.AC5]
screens: [SCR-SESS-01, DLG-SESS-02, SCR-SHELL-06]
source: [SRC-9#awaiting, SRC-9#permission-cards, SRC-8#trust]
hash: 06feb4d9da9c
pins: [definition@0.2.0]
---

G1: Notice that an agent waits for me, reach it in one step and answer it myself.
P1: A session is running and the agent needs a permission, an answer or a trust decision.
T1: The agent's hook reports that it is waiting for the person (a permission prompt or a question).
S1: The session's dot turns amber and flashes in the sidebar, the dock tab and the Agents list; the Dock Icon badge counts waiting sessions; the Inbox gains a row "Agent waiting: Implementer · #41" (SCR-SHELL-06).
S2: If the app is not frontmost and notifications are allowed, a notification names the project and the session.
S3: The person clicks the row, the dot or the notification; the dock opens on that session with the terminal focused (SCR-SESS-01).
S4: The terminal shows the agent's own prompt. The person reads it and answers by typing in the terminal.
S5: The hook reports working; the dot turns green and the inbox row leaves every app.
X1: S4 — the session uses the chat transport → the permission request appears as a card with the tool and the exact command, and the buttons Allow once, Allow always and Deny; the person's click is sent as the decision and nothing else (DLG-SESS-02).
X2: S3 — the session is in an app that is not running → the app opens it (the session lives in the workspace, UXD-3) and shows the terminal.
X3: S5 — the person closes the session instead of answering → it ends; the inbox row clears; the item's state is unchanged.
O1: The decision is the person's answer in the terminal (or the card button); Claude records it in its own transcript. The app records nothing in the project.
K1: The app never answers a trust or permission prompt (UXR-SESS-001).
W1: Answer in the terminal where the session runs. For a delegated run stopped at `needs-input`: read `.specitout/delegations/<id>/question.md`, write the answer to a file, `sio-delegate answer <id> --answer-file answer.md`, then `sio-delegate status <id>`.
