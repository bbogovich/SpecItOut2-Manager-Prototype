---
id: UXR-SESS-001
title: The app never answers a trust or permission prompt
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
serves: [F-SESS-3]
applies_to: [SCR-SESS-01, DLG-SESS-01, DLG-SESS-02]
source: [SRC-8#trust, SRC-9#permission-cards]
hash: 9b0e31b9b746
pins: [definition@0.2.0]
---

C1: The app MUST NOT send keystrokes or any input to a session that is at a trust or permission prompt, except what the person types.
C2: The app MUST hold a prompt file until the session is ready for input and the folder is trusted; it MUST NOT answer a trust question by writing to `~/.claude.json`.
C3: Permission requests of a chat session MUST be shown as a card with tool and exact command; the card's buttons MUST be the only way the app answers one.
C4: A session in a terminal MUST keep its prompts visible in the terminal; the app MUST NOT hide them behind its own control.
V1: A test with a fake session at a permission prompt: after the waiting signal, the app has written no byte to the session until the person types.
V2: Review of the code: no path writes to a session's input except typed input, the prompt-file pointer after readiness, and card decisions.
