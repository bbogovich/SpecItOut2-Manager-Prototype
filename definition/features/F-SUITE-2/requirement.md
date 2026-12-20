---
id: F-SUITE-2
title: One workspace and one inbox across the apps
status: active
version: 0.2.0
rev: 0
page: FEAT.SUITE
slot: features
order: 2
source: [SRC-2#UXD-23, SRC-2#concept, SRC-9#needs-attention]
requires: [F-SUITE-1]
hash: a671139490a6
---

G1: Every app sees the same projects and the same decisions waiting, so nothing waits unseen because it belongs to another app.
C1: A workspace is a person's local group of projects — SpecItOut tiers and VibeItOut prototypes — shared by every app of the suite on that machine.
C2: Every app lists every decision waiting on the acting role in any project of the workspace, and names the app that owns each one.
C3: Adding, removing or reconfiguring a project in one app is seen by every other app without restarting it.
AC1: A project added to a workspace in SpecItOut appears in the other running apps within five seconds (UC-1).
AC2: The decisions listed for a role are the same in every app, and each is listed once (UC-2).
AC3: A decision taken in one app leaves the list in every app within five seconds of the plugin client recording it (UC-2).
