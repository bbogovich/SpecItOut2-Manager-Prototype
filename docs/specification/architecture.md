---
title: Architecture of the suite
spec_version: 0.2.1
status: draft
updated: 2026-12-21
page_id: ARCH
---

# Architecture of the suite

How the five apps are built: one core library shared by every app on every platform, one UI kit per
platform, and thin app targets. The design's suite decision (UXD-1) is realised here.

```mermaid
flowchart LR
```

## Elements

### A-CORE-1 — Suite core library

**Requirement.** One library holds the logic of all five apps on all three platforms.

**Rationale.** HackCAD's core library with a C ABI, wrapped for Swift and used directly by Qt, shows the
pattern works: one implementation of derived status and anchoring, so the platforms never disagree (F-SUITE-6).

**Verification.** The shared conformance tests (A-CORE-7) on every platform.

---

### A-CORE-2 — Plugin client adapter

**Requires:** A-CORE-1

**Requirement.** The apps are thin clients of the plugins (F-SUITE-5).

**Rationale.** The plugins already enforce the lifecycle's rules for agents; the apps must be under the same rules.

**Verification.** A fixture project with a wrapper on PATH that logs every client call.

---

### A-CORE-3 — Workspace store

**Requires:** A-CORE-1

**Requirement.** The only state the apps own (F-SUITE-5 C2).

---

### A-CORE-4 — Project watcher

**Requires:** A-CORE-2

**Requirement.** Freshness without polling every client (PAT-9).

---

### A-CORE-5 — Agent session host

**Requires:** A-CORE-1

**Requirement.** Sessions belong to the workspace, not to a window (UXD-3).

**Rationale.** The original app's registry-owned PTYs and BusySpec's hook-based activity, combined.

---

### A-CORE-6 — Documentation viewer engine

**Requires:** A-CORE-2

**Requirement.** Read and annotate any tier's site without touching the project.

---

### A-CORE-7 — C interface and conformance tests

**Requires:** A-CORE-1

---

### A-UI-1 — macOS apps and UI kit

**Requires:** A-CORE-7

---

### A-UI-2 — Windows and Linux apps and UI kit

**Requires:** A-CORE-7

## Decisions

### ADR-1 — Windows and Linux in Qt over a shared C++ core

**Requirement.** One core, native shells.

**Rationale.** Qt can call a C++ core directly; Electron would need the logic again in JavaScript or a
bridge, and brings npm's dependency sprawl. Qt's LGPL is acceptable linked dynamically. The macOS apps stay
SwiftUI (sdd.json: swift, macos, swiftui); Swift Package Manager builds the C++ core as a target.

**Alternatives.** The earlier direction (P52, October 2026) was to build an Electron app and a .NET
(Avalonia) app in parallel for Windows and Linux and keep the better one. The developer confirmed
on 2026-12-21 that this decision replaces it: Qt builds are proving effective in HackCAD, and a Qt app
can share the C++ core with the Mac apps while neither Electron nor Avalonia can. Electron with a Node core: rejected (two languages, large downloads,
dependency sprawl). .NET with Avalonia: small and well suited to Linux, but it would need the core
through P/Invoke and a second UI kit; kept as the fallback if Qt's licensing proves unworkable. Swift on Windows and Linux: rejected (no mature UI toolkit there). Rust core: possible, but C++
matches Qt and the HackCAD precedent.

---

### ADR-2 — Terminal emulators

**Rationale.** The original app already embeds SwiftTerm; libvterm is small, stable and MIT, and leaves
rendering to the Qt kit.

---

### ADR-3 — Agent sessions hosted in phases

---

### ADR-4 — Deep links by URL scheme

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.1 | 2026-12-21 | Qt over Electron confirmed by the developer; the earlier Electron/Avalonia direction (P52) is replaced |
| 0.2.0 | 2026-12-19 | Page created |
| 0.2.0 | 2026-12-19 | Page created |
