---
id: F-SESS-2
title: Everyone sees what every agent is doing
status: active
version: 0.2.0
rev: 0
page: FEAT.SESS
slot: features
order: 2
source: [SRC-9#activity, SRC-8#activity, SRC-2#UC-IMPL-05]
requires: [F-SESS-1]
hash: 9fbcee1dfaf9
---

G1: A person can tell at any moment what every agent in the workspace is doing: working, waiting for them, idle or failed.
C1: Each session reports one of four states, taken from the agent's own hook reports.
C2: Where hook reports are not available, a state is inferred from the session's output and is marked as estimated.
C3: A session that says it is working but reports nothing for a configurable time is flagged as stalled.
C4: All sessions of the workspace are listed with their app, project, task, state, time in that state and tokens used.
AC1: A session's shown state changes within two seconds of the agent's hook report (UC-1).
AC2: A state taken from output instead of hooks is marked "estimated" wherever it is shown (UC-1).
AC3: A working session with no hook report for the configured time (default ten minutes) is shown as stalled, not as working (UC-1).
AC4: The list shows, for every session of the workspace, its app, project, task, state, time since the state began and token count (UC-1).
A1: F-SESS-1
N1: The hooks are the plugin's and the CLI's own; the app reads their reports and does not edit a user's global settings.
