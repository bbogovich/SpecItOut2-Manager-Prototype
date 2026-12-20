---
id: F-SHELL-1
title: One window per workspace with the shared parts
status: active
version: 0.2.0
rev: 0
page: FEAT.SHELL
slot: features
order: 1
source: [SRC-2#UXD-24, SRC-2#SCR-SHELL-01, SRC-2#window-anatomy]
requires: [F-SUITE-2]
hash: ff0b2208c76f
---

G1: A person works in one window that shows the whole workspace and the item in front of them, and sees the same shape in every app of the suite.
C1: The window lists every project of the workspace grouped by kind, with the library, the inbox and the running agents.
C2: For the selected item, the window shows where it stands, how it traces to other items and the decisions taken on it.
C3: The window adapts to its size, showing fewer parts when small and never losing a function.
C4: The window remembers its layout, selection and view for the next launch.
AC1: Opening any app opens a window on the workspace last used, showing every project in it grouped by kind (UC-1).
AC2: Every app shows the same inbox count, running agents and library entries for the workspace (UC-1).
AC3: For any selected item, the person sees its derived status, its trace links and every decision taken on it, with who decided and in which role (UC-1).
AC4: The window is usable from 800 by 560 points up; every function stays reachable when parts are hidden for size (UC-1).
AC5: Layout, selection and view are restored on the next launch (UC-1).
A1: F-SUITE-2
