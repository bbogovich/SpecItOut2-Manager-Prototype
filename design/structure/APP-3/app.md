---
id: APP-3
title: VibeItOut window
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-1]
source: [SRC-4#s14, SRC-11]
hash: 144d4b1eed58
pins: [definition@0.2.0]
---

W1: One window per prototype (a prototype is one repository with its docs worktree and issues branch); several prototypes may be open at once.
V1: Prompt (⌘1) — the chat session running vibe-change, with what the last prompt created and the issues it filed (SCR-VIBE-02).
V2: Run (⌘2) — the queue with run controls, the runner session, health (SCR-VIBE-01).
V3: Site (⌘3) — the as-built documentation with changes since last look and Prompt about this (SCR-VIBE-03).
V4: Health (⌘4) — health, audits and graduation (SCR-VIBE-04, DLG-VIBE-02).
V5: navigation — A frozen (graduated) prototype opens read-only on Site, with links to the SpecItOut projects it graduated into.
V6: navigation — The sidebar shows the workspace like every app (APP-6); SpecItOut projects offer Open in SpecItOut or BuildItOut.
R1: Prototyper → Run when the run is playing, Prompt otherwise.
