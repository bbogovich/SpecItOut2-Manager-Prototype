---
id: SRC-8
title: "The original SpecItOut app (frozen)"
recorded: 2026-12-19
---

> Recorded by reference: DevTools/SpecItOut/app, the native macOS app frozen in November 2026 (about 25,000 lines of Swift). What is carried over: the strict split of a UI-free Core from the views; every issue read and write through the CLI as JSON; terminals owned by a registry so they survive navigation (SwiftTerm as the emulator view, forkpty in Core); role sessions (Terminal, Reviewer, Implementer) with prompt-file hand-off and the folder-trust wait; busy and idle from OSC titles, OSC 9;4 progress and Claude hook files; the Docs mode with a plain-JS annotation layer anchored to blocks; the vault query viewer, statistics, graph diagram and note access. Its weak points: a 2,000-line app model, keystroke hand-off with fixed sleeps, headless runs failing on permission prompts, no streaming or cancellation of CLI calls. Cite as SRC-8#docs-mode.
