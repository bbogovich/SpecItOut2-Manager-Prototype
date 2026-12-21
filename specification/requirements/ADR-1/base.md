---
id: ADR-1
title: Windows and Linux in Qt over a shared C++ core
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: decisions
order: 1
realizes: [F-SUITE-6]
source: [SRC-1]
hash: 24f0b32fcc29
---

C1: The Windows and Linux apps SHALL be built with Qt 6 over the suite core (A-CORE-1), not with Electron.
C2: The suite core SHALL be C++20 with a C interface, so the Swift apps and the Qt apps share it.
V1: No platform app re-implements derived status, anchoring or client calls.
<!-- file: prose.md -->
**Requirement.** One core, native shells.

**Rationale.** Qt can call a C++ core directly; Electron would need the logic again in JavaScript or a
bridge, and brings npm's dependency sprawl. Qt's LGPL is acceptable linked dynamically. The macOS apps stay
SwiftUI (sdd.json: swift, macos, swiftui); Swift Package Manager builds the C++ core as a target.

**Alternatives.** The earlier direction (P52, October 2026) was to build an Electron app and a .NET
(Avalonia) app in parallel for Windows and Linux and keep the better one. This decision replaces it,
pending the developer's confirmation, because a Qt app can share the C++ core with the Mac apps while
neither Electron nor Avalonia can. Electron with a Node core: rejected (two languages, large downloads,
dependency sprawl). .NET with Avalonia: small and well suited to Linux, but it would need the core
through P/Invoke and a second UI kit; kept as the fallback if Qt's licensing proves unworkable. Swift on Windows and Linux: rejected (no mature UI toolkit there). Rust core: possible, but C++
matches Qt and the HackCAD precedent.
