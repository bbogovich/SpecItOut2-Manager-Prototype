---
id: ST-5
title: Queue entries
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-9#queue]
applies_to: [SCR-IMPL-01, SCR-VIBE-01]
hash: 60c037fa7904
pins: [definition@0.2.0]
---

S1: state planned: queued with --plan; holds the issue against a second trigger, locks nothing
S2: state waiting: dispatched to a run
S3: state in-progress: the run started it; the issue is locked to that run
S4: state done, failed, cancelled: finished
T1: S1 → S2 — dispatch (SpecItOut projects) or vio run next (prototypes)
T2: S2 → S3 — the session runs issues start --run
T3: S3 → S4 — issues finish --run --result done|failed, or cancel
V1: An active entry whose run's process is gone is shown stale, never as working; recovery is issues resume.
