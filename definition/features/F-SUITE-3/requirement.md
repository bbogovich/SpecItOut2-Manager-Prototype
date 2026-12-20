---
id: F-SUITE-3
title: Agents visible and reachable from every app
status: active
version: 0.2.0
rev: 0
page: FEAT.SUITE
slot: features
order: 3
source: [SRC-1, SRC-9#activity, SRC-8#terminals]
requires: [F-SUITE-2]
hash: ac07595fae78
---

G1: A person always knows which agents are working, which wait for them and which failed, whichever app they are in.
C1: Agent sessions are started in the project's folder from any app, on an item of that app's stages.
C2: Every app lists every running agent session of the workspace with its project, task and state, and can show any of them.
C3: An agent waiting for a person is signalled in every app and is one step away.
C4: A session keeps running when the person switches view, project or app.
AC1: A session started in BuildItOut is listed, with the same state, in SpecItOut's agent list within five seconds (UC-1).
AC2: When an agent waits for a person, every running app of the suite signals it within five seconds (UC-2).
AC3: Switching view, project or app never ends or restarts a session (UC-1).
N1: Whether sessions survive quitting every app is open (UXQ-2).
