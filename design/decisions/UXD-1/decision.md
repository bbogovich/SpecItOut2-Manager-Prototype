---
id: UXD-1
title: A suite of five focused apps over one core
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1]
source: [SRC-11, SRC-2#UXD-24]
hash: 80845201557d
pins: [definition@0.2.0]
---

D1: The lifecycle is served by five apps — SpecItOut, MockItOut, ArchItOut, BuildItOut and VibeItOut — over one shared core and one shared UI kit, rather than by one app with role modes.
Y1: Each app shows only one kind of work, so its views, toolbar and inbox stay small; the designer's canvas, the developer's queue and terminals, and the PO's board never compete for one window. Each app can be released on its own schedule and its full design lives in its own repository. Sharing the core and kit keeps the cost of five apps near that of one: the logic, the window shell, the inbox and the agent dock are written once.
A1: One app with Acting as switching modes (SRC-2's proposal): rejected; seven role layouts in one window made every view carry controls for others, and the window could not serve a prototype and a product equally.
A2: Separate apps with nothing shared: rejected; decisions and agents waiting in another app would be invisible, which is the problem the user wanted solved.
