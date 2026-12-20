---
title: SpecItOut-Prototype Specification
spec_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: HOME
---

# SpecItOut-Prototype Specification

This specification governs how the SpecItOut suite is built: the shared core library, the per-platform UI
kits, the agent session host, the documentation viewer and the decisions behind them. The behaviour of each
screen is in the design; the requirements here say what the code must guarantee.

The prototype builds the macOS apps first (Swift Package Manager, SwiftUI). The core is C++20 behind a C
interface, so the later Windows and Linux apps (Qt 6) reuse it unchanged ([ADR-1](architecture.md)).

- [Architecture of the suite](architecture.md): elements (`A-`) and decisions (`ADR-`).
- Requirements (`R-`) are added per feature as the prototype's issues are specified; each cites the design
  items it implements.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.1.0 | 2026-01-01 | Initialized |
| 0.2.0 | 2026-12-19 | Scope and architecture |
