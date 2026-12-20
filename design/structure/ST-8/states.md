---
id: ST-8
title: Annotation
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-10#annotations]
applies_to: [SCR-DOC-01]
hash: c277ccb57275
pins: [definition@0.2.0]
---

S1: state draft: on this machine only
S2: state filed: became an issue, clarification or page note (the issue carries the anchor)
S3: state prompted: sent to an agent; a draft is being written or waits for review
S4: state resolved: the issue closed, or the draft was accepted or discarded
S5: state stale: its quoted text changed
S6: state orphaned: its quoted text is gone
T1: S1 → S2 — File; S1 → S3 — Ask an agent
T2: S3 → S4 — Accept or Discard the draft
T3: S1 → S5, S1 → S6 — the page changed underneath
T4: S5 → S1 — the person re-anchors it
