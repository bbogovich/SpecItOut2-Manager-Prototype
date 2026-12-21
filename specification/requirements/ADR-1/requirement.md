---
id: ADR-1
title: Windows and Linux in Qt over a shared C++ core
status: active
version: 0.2.1
rev: 1
page: ARCH
slot: decisions
order: 1
realizes: [F-SUITE-6]
source: [SRC-1]
hash: 3bb38068fb6b
refs: [A-CORE-1]
---

C1: The Windows and Linux apps SHALL be built with Qt 6 over the suite core (A-CORE-1), not with Electron.
C2: The suite core SHALL be C++20 with a C interface, so the Swift apps and the Qt apps share it.
V1: No platform app re-implements derived status, anchoring or client calls.
