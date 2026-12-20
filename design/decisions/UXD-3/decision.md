---
id: UXD-3
title: Agent sessions belong to the workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-8#terminals, SRC-9#sessions]
hash: 45d095a01e67
pins: [definition@0.2.0]
---

D1: Agent sessions are owned by a session host shared by the suite, not by an app window; every app lists and attaches to every session of the workspace. Phase 1: the host runs inside whichever app started the session, and the session ends when that app quits (with a warning). Phase 2: a per-user host process keeps sessions running when every app quits.
Y1: Switching to the app of another role must not hide or end the agents working for the first. The original app's registry-owned sessions (SRC-8) already survived navigation; the suite extends that across apps.
A1: Sessions owned by each app: rejected; a solo developer would lose track of agents in apps they are not looking at.
A2: A per-user host from the start: deferred; it needs a process the person can see and stop, and its lifecycle is UXQ-2.
