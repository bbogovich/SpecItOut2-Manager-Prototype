---
id: A-UI-2
title: Windows and Linux apps and UI kit
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 9
requires: [A-CORE-7]
realizes: [F-SUITE-6]
hash: df1184565435
---

C1: The Windows and Linux apps SHALL be Qt 6 apps in C++20 calling the core directly, with one shared Qt library for the shared parts of every window.
C2: The Qt UI kit SHALL embed terminals with libvterm and web content with Qt WebEngine.
C3: The Qt apps SHALL link Qt dynamically and use no GPL-only Qt module.
V1: The Qt apps pass the same conformance suite and the persona tutorials' acceptance steps.
