---
id: UXQ-2
title: Sessions surviving every app quitting
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-2#UXQ-7]
hash: ccf641716d81
pins: [definition@0.2.0]
---

Q1: When the person quits the last app of the suite, do the agent sessions keep running?
O1: No: the last app warns and ends them (phase 1 of UXD-3).
O2: Yes: a per-user session host keeps them, shown in the menu bar, and the apps reattach on launch.
R1: O1 for the first release; O2 when the session host exists.
