---
id: F-SHELL-3
title: App switching and context
status: active
version: 0.2.0
rev: 0
page: FEAT.SHELL
slot: features
order: 3
source: [SRC-2#UXD-4, SRC-11#UXD-4]
requires: [F-SUITE-4]
hash: ff4f0c18ffc8
---

G1: Moving to another app of the suite, or to another project or workspace, keeps the person's place and context.
C1: Any item can be opened in the app that owns the work on it, in the same workspace, project and acting role.
C2: When that app is not installed, the item is still shown, read-only, with the plugin command that would do the work.
C3: Returning to the previous app lands where the person left it.
C4: Switching workspace or project restores the place last held there.
AC1: Any item can be opened in the app of the suite that owns the work on it, landing on the item in the same workspace, project and acting role (UC-1).
AC2: When that app is not installed, the item opens read-only and shows the plugin command that does the work (UC-1).
AC3: Returning to the app the person came from lands on the view and selection they left (UC-1).
AC4: Switching to another workspace or project restores the view, selection and acting role last used in it (UC-2).
A1: F-SUITE-4
