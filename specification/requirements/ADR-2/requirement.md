---
id: ADR-2
title: Terminal emulators
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: decisions
order: 2
realizes: [F-SUITE-3]
hash: 3509eb7a2424
---

C1: The macOS apps SHALL use SwiftTerm (MIT) and the Qt apps libvterm (MIT) to emulate terminals.
C2: The suite SHALL NOT use qtermwidget or another GPL terminal widget.
V1: The dependency list names only MIT or LGPL terminal code.
