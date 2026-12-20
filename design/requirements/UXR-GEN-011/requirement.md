---
id: UXR-GEN-011
title: Agent work is visible
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-SESS-1]
applies_to: [SCR-SESS-01]
source: [SRC-2#UXR-GEN-011, SRC-2#UXD-3]
hash: aaae98a2c921
pins: [definition@0.2.0]
---

C1: Every running agent session MUST be listed in the sidebar of every app with a state dot; a session waiting on a person MUST be signalled in the sidebar, the inbox and a notification; item state MUST change only when the agent's own commands change it.
V1: Start a session in one app; it appears in the other apps within five seconds. A question flashes the dot.
