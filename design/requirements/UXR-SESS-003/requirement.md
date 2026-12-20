---
id: UXR-SESS-003
title: Sessions survive switching view, project and app
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
serves: [F-SESS-1]
applies_to: [SCR-SESS-01, SCR-SESS-02]
source: [SRC-2#UXD-3, SRC-8#sessions, SRC-2#UXQ-2]
hash: 5f1cff70c6ba
pins: [definition@0.2.0]
---

C1: A session MUST be owned by the core's registry, not by a view or a window; leaving a view, project or app MUST NOT end it.
C2: Every app MUST list every running session of the workspace and attach to it with its scrollback.
C3: Quitting the last app while sessions run MUST ask; whether sessions can continue without a window is UXQ-2.
C4: A session MUST NOT start in the home folder or the documents folder; it starts in the project folder, or `~/.specitout`.
V1: Start a session in one app, switch view, project, then open a second app: the same session shows with its history.
V2: Quit with a working session: the app asks before ending it.
