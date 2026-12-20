---
id: F-SHELL-2
title: Several windows
status: active
version: 0.2.0
rev: 0
page: FEAT.SHELL
slot: features
order: 2
source: [SRC-2#UXD-24]
requires: [F-SHELL-1]
hash: f4f44e4e326f
---

G1: A person can keep two pieces of work open side by side without one disturbing the other.
C1: A person can open more than one window on a workspace, or on different workspaces.
C2: Each window has its own project context, view and acting role.
C3: A decision taken in one window shows in all the others.
C4: Open windows return at the next launch.
AC1: Any number of windows can be open on one workspace or on different workspaces (UC-1).
AC2: Changing the project, view or acting role in one window changes nothing in another (UC-1).
AC3: A decision taken in one window shows in every other window within five seconds (UC-1).
AC4: At launch the windows that were open at quit open again at the same place (UC-1).
A1: F-SHELL-1
