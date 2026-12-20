---
id: APP-1
title: SpecItOut window
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1, F-SUITE-2]
source: [SRC-2#information-architecture, SRC-11]
hash: 8fb29e0d2c8a
pins: [definition@0.2.0]
---

W1: One main window per workspace; several may be open (⌃⌘N, or Open in New Window on a project), each with its own view, project and acting role (SRC-2#UXD-24).
W2: Separate windows: Welcome and setup checklist (SCR-SET-01), Workspace manager (SCR-SET-02), Settings (SCR-SET-03, shared by every app of the suite).
V1: Define (⌘1) — feature board, feature detail, change requests, ingest, personas, roadmap (SCR-DEF-01, SCR-DEF-02).
V2: Specify (⌘2) — the specification document with annotations, incoming batches, change sets (SCR-SPEC-01, SCR-SPEC-02, SCR-SPEC-03).
V3: Release (⌘3) — acceptance items, release candidate, readiness, notes, go or no-go (SCR-DEL-01, SCR-DEF-07).
V4: Trace (⌘4) — forward and backward trace, gaps and suspects, change log (SCR-TRC-01, SCR-TRC-02).
V5: Library, in the sidebar rather than the view picker — Docs (SCR-DOC-01), Vault (SCR-KNW-01), Reports (SCR-CST-01).
V6: Inbox and Activity, at the top of the sidebar; the Inbox is the home view (SCR-SHELL-06).
V7: navigation — The view picker shows only the views the selected project's kind supports: a definition shows Define and Trace; a specification Specify and Trace; a product (several tiers) all four; a prototype shows none and offers Open in VibeItOut (APP-7).
V8: navigation — Selecting an implementation project shows its trace and documentation here and offers Open in BuildItOut for its queue.
R1: Product Owner → Define; Spec Maintainer → Specify; Workspace owner → Inbox; Solo developer → Inbox.
