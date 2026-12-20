---
id: ST-7
title: VibeItOut run
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-4#s14]
applies_to: [SCR-VIBE-01]
hash: c449d38a4d57
pins: [definition@0.2.0]
---

S1: state stopped: nothing runs
S2: state playing: vio run next hands planned entries to fresh implementer sessions
S3: state pausing: the current issue finishes; no new one starts
S4: state interrupted: the run ended without finishing an entry; recovery needed
S5: state frozen: graduated; never plays again
T1: S1 → S2 — Play (vio run play; --allow-red to run features while the code is red)
T2: S2 → S3 → S1 — Pause, then the current issue finishes
T3: S2 → S1 — Stop
T4: S2 → S4 — the runner's process died; Resume inspects both worktrees
T5: S1 → S5 — vio graduate --freeze
V1: While the code status is red, playing holds back features (held_by_health) unless allowed.
