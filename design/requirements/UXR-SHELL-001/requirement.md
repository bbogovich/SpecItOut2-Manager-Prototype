---
id: UXR-SHELL-001
title: Window sizes
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
serves: [F-SHELL-1]
applies_to: [SCR-SHELL-01]
source: [SRC-2#window-anatomy]
hash: d292364b485f
pins: [definition@0.2.0]
---

C1: At 1280 points wide or more the window MUST show sidebar, content and inspector together; from 960 to 1279 the inspector MUST overlay the content; below 960 the sidebar MUST collapse; the minimum window size MUST be 800 by 560 points.
C2: Hiding a part MUST NOT remove a function: every control of a hidden part is reachable from the toolbar or a menu.
V1: Resize the window across each threshold and run the same decision at each width.
