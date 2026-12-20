---
id: ADR-3
title: Agent sessions hosted in phases
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: decisions
order: 3
realizes: [F-SUITE-3]
source: [SRC-2#UXQ-7]
hash: 55eafb3e3285
---

C1: In the first release, the session host SHALL run in the app that started the session, and quitting the last app SHALL warn and end its sessions.
C2: A later release MAY move the session host into a per-user process shown in the menu bar, so sessions survive every app quitting (UXQ-2).
V1: Quitting an app with running sessions shows the warning naming them.
