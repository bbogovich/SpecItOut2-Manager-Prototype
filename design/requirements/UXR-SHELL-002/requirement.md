---
id: UXR-SHELL-002
title: Each window keeps its own context
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
serves: [F-SHELL-2]
applies_to: [SCR-SHELL-01, DLG-SHELL-03]
source: [SRC-2#UXD-24]
hash: 10cd775d716c
pins: [definition@0.2.0]
---

C1: The project context, view, selection and acting role MUST be per window; the inbox and the agents MUST be per workspace.
C2: A window MUST restore its own context at launch.
V1: Open two windows in different roles; change one; the other is unchanged. Quit and relaunch; both return.
