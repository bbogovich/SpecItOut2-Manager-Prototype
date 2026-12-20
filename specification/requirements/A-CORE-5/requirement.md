---
id: A-CORE-5
title: Agent session host
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 5
requires: [A-CORE-1]
realizes: [F-SUITE-3]
source: [SRC-8#terminals, SRC-9#activity]
hash: ab2dd818aa11
---

C1: The session host SHALL start agent sessions in a pseudo-terminal in the project's folder, never in the person's home folder.
C2: The session host SHALL derive each session's activity (working, waiting for you, idle, failed) from the agent CLI's hooks, configured for the session without changing the project's settings.
C3: The session host SHALL hand work to a session by writing a prompt file in the project and sending one line that names it.
C4: The session host SHALL NOT send input while the session's folder-trust or permission prompt is open.
C5: The session host SHALL let every app of the suite list, attach to and detach from every session of the workspace.
C6: In its first version the session host SHALL run inside the app that started the session (ADR-4).
V1: A session started in one app is listed with the same state in another within five seconds; no keystroke is sent to a session showing the trust prompt.
