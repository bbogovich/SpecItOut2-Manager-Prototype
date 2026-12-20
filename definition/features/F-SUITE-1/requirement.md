---
id: F-SUITE-1
title: Five focused apps over one workspace
status: active
version: 0.2.0
rev: 0
page: FEAT.SUITE
slot: features
order: 1
source: [SRC-11, SRC-5#s25, SRC-1]
hash: d418091a61a4
---

G1: Each participant works in an app made for their part of the lifecycle, without losing sight of the whole.
C1: The lifecycle is served by five apps: SpecItOut (setup, initialize, define, specify, accept and deliver, trace, documentation, vault, reports), MockItOut (design), ArchItOut (the architect bridge), BuildItOut (implement, review, verify, correct for SpecItOut projects) and VibeItOut (prototypes).
C2: Each app offers only the actions of the stages it owns; everything else is visible read-only and one step away in the app that owns it.
C3: SpecItOut is the hub: a person who installs one app installs SpecItOut, and it can open, or point to, every other app.
AC1: Every stage and every human gate of the SpecItOut and VibeItOut lifecycles is owned by exactly one app (UC-1).
AC2: A person holding several roles reaches the app of each role from any other app in one step (UC-2).
AC3: An app shows no control for a decision another app owns; it shows where that decision is taken (UC-2).
N1: The split was chosen over one consolidated app so each app stays focused (SRC-11); the design records it as UXD-1.
