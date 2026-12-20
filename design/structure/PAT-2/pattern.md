---
id: PAT-2
title: Agent work in the open
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-2#interaction-patterns, SRC-8#hand-off, SRC-9#activity]
hash: 8e5d975c69c9
pins: [definition@0.2.0]
---

R1: Every action that asks an agent to work (Draft, Review, Implement, Run audit, Prompt about this) starts or reuses a session in the agent dock (DLG-SESS-01) and shows it; nothing runs hidden.
R2: The work is handed over as a prompt file in the project and a one-line instruction pointing at it; the app never types a conversation into a session.
R3: An item's state changes only when the agent's commands change it (a label, a queue entry, a commit); the app shows the change when it happens, never before.
R4: While an agent works on an item, the item shows a working badge with the session; clicking it shows the session.
R5: An agent waiting for the person turns its dot amber and flashing in every app's sidebar and dock, and adds a row to the inbox.
X1: Implement #41 → BuildItOut enqueues #41, starts an implementer session in the project folder, and the dock shows it working; #41 moves to in-progress when the session runs `sio issues start`.
