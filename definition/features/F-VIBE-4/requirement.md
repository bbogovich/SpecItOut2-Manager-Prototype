---
id: F-VIBE-4
title: Answer parked questions
status: active
version: 0.2.0
rev: 0
page: FEAT.VIBE
slot: features
order: 4
source: [SRC-4#14, SRC-4#vibe-answer]
requires: [F-VIBE-3]
hash: 7a3fff580f1c
---

G1: A person sees every question an agent parked while building, answers it once, and the work resumes without further steps.
C1: A question an agent could not settle is parked on its issue and the issue waits; issues that depend on it wait too.
C2: The question, the agent's options and the issue are shown together.
C3: The answer is recorded on the issue; the issue returns to ready and is queued again; its dependents are released.
AC1: Every parked question appears with its issue and the agent's options (UC-1).
AC2: An answer is recorded as a comment on the issue, with the person's identity (UC-1).
AC3: After an answer, the issue is ready and queued again, and the issues that waited on it are no longer blocked (UC-1).
AC4: An issue with an open question is never started by the run (UC-1).
N1: Built by `vibe-answer`: needs-clarification, then feedback-provided, then ready, then `enqueue --plan`.
