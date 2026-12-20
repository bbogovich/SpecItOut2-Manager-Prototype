---
id: F-SUITE-4
title: Moving between apps without losing place
status: active
version: 0.2.0
rev: 0
page: FEAT.SUITE
slot: features
order: 4
source: [SRC-5#s25, SRC-6#s11, SRC-7#s11]
requires: [F-SUITE-1]
hash: fb0df94cc91e
---

G1: Work that crosses apps continues on the same item, and the person can return to where they were.
C1: Every item a person can see can be opened in the app that owns it, on that item.
C2: An app opened on an item from another app can return the person to the item they came from.
C3: When the owning app is not installed, the item is shown read-only with the terminal command that does the work.
C4: Each app keeps its place per workspace and project — view, selection, inspector — across switches and restarts.
AC1: Opening an item in its owning app shows that item, in that project, within two seconds when the app is already running (UC-1).
AC2: After working in the other app, one action returns the person to the item and app they came from (UC-1).
AC3: With the owning app missing, the person sees the item and the exact command to run instead (UC-2).
