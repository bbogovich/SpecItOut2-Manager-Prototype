---
id: UXR-SESS-002
title: Activity comes from hooks
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
serves: [F-SESS-2]
applies_to: [SCR-SESS-01, SCR-SESS-02]
source: [SRC-9#activity, SRC-8#activity]
hash: acc79d7b6d7e
pins: [definition@0.2.0]
---

C1: A session's state MUST come from the agent's hook reports (session start, prompt submit, tool use, notification, stop, session end).
C2: Output scraping MAY be used only when hooks are not reporting, and the state it yields MUST be marked "estimated" wherever shown.
C3: The app MUST pass hooks through a per-session settings file; it MUST NOT edit the person's global Claude settings.
C4: A state MUST NOT be shown as working if no hook report arrived for the stall time; it MUST be shown as stalled.
V1: A session with hooks shows a solid dot; with the hook file removed, the dot becomes hollow and "estimated".
V2: The user's `~/.claude/settings.json` is byte-identical before and after a session.
