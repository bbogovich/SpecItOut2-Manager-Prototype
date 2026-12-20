---
id: ST-3
title: Implementation issue labels (SpecItOut projects)
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#label-lifecycles]
applies_to: [SCR-IMPL-01, SCR-COR-01]
hash: 0d3fce1c0a42
pins: [definition@0.2.0]
---

S1: state ready: cut by decomposition with its spec references
S2: state in-progress: an implementer session holds it
S3: state implemented: code committed, tests pass
S4: state in-review: the work item's review is open
S5: state approved: the reviewer approved the reviewed tree
S6: state verified: merged and verified by sdd-verify
S7: state closed: the developer signed off (completed)
S8: state triage, diagnosed, spec-gap: a bug before it is ready; spec-gap waits on an upstream correction
S9: state needs-clarification, feedback-provided, blocked, spec-drift
T1: S1 → S2 → S3 → S4 — the queue runs it
T2: S4 → S5 — a person approves the review; never an agent
T3: S5 → S6 → S7 — merged, verified, signed off
T4: S8 → S1 — a bug diagnosed with spec references and an analysis comment
V1: BuildItOut shows these; SpecItOut shows them read-only in trace.
