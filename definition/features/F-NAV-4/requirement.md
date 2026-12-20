---
id: F-NAV-4
title: Notifications
status: active
version: 0.2.0
rev: 0
page: FEAT.NAV
slot: features
order: 4
source: [SRC-2#UC-NAV-06]
requires: [F-SUITE-3]
hash: e2a73ab0e4c1
---

G1: A person who is elsewhere is told when something starts to wait on them and goes straight to it.
C1: A notification arises when a decision starts to wait on the person, an agent asks them a question, a run fails or an item of theirs becomes suspect.
C2: Acting on a notification opens the item in the app that owns it.
C3: Each kind can be switched off and the system's do-not-disturb is respected.
C4: A notification is withdrawn when the matter is resolved elsewhere.
AC1: A notification arises when a decision starts to wait on the acting role, an agent asks a question, a run fails or an item of the person's becomes suspect (UC-1).
AC2: Acting on a notification opens the item in the app that owns it, in the right context (UC-1).
AC3: Each kind can be switched off, and the system's do-not-disturb is respected (UC-1).
AC4: A notification is withdrawn when the matter is resolved in any app (UC-1).
N1: Later release.
