---
id: ST-4
title: Prototype issue labels
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-4#s14]
applies_to: [SCR-VIBE-01]
hash: bdc4008d7782
pins: [definition@0.2.0]
---

S1: state triage, ready: filed; an agent files complete issues at ready
S2: state in-progress: the runner holds it
S3: state needs-clarification: parked with a question; its dependents wait as blocked
S4: state feedback-provided: answered; re-queued
S5: state done: the queue entry finished done, the issue closed completed, commits carry Issue:, Docs: and Spec-Ref: trailers
T1: S1 → S2 — vio run next hands it to a fresh implementer
T2: S2 → S5 — the floors hold (tests, vio-docs check, vio commit)
T3: S2 → S3 — the implementer cannot decide; it comments and finishes the entry failed
T4: S3 → S4 → S1 — vibe-answer records the answer and re-enqueues it
V1: No approved, in-review, implemented or verified in a prototype; nothing asks a person to approve.
