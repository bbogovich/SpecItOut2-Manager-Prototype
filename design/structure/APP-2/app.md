---
id: APP-2
title: BuildItOut window
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1]
source: [SRC-11, SRC-2#information-architecture]
hash: e74fa18d9a65
pins: [definition@0.2.0]
---

W1: One main window per workspace, opened on a SpecItOut implementation project; several allowed, as in SpecItOut.
V1: Queue (⌘1) — work items with their issues in dependency order, the queue and what to do next (SCR-IMPL-01, SCR-IMPL-02).
V2: Sessions (⌘2) — every agent session of the workspace (SCR-SESS-02); the agent dock shows the selected one.
V3: Review (⌘3) — review items and the change map, the knowledge pack, the diff (SCR-REV-01).
V4: Verify (⌘4) — verification items and item runs (SCR-TEST-02).
V5: Bugs (⌘5) — triage and diagnosis (SCR-COR-01).
V6: Ledger (⌘6) — requirements status, handoffs and reconciliation, forge sync (stubs in this outline).
V7: navigation — A definition, design or specification project selected in the sidebar offers Open in SpecItOut (or MockItOut, ArchItOut); a prototype offers Open in VibeItOut.
R1: Developer → Queue; Reviewer → Review; QA Tester → Verify.
