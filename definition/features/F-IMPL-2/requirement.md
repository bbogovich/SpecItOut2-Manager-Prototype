---
id: F-IMPL-2
title: Supervise agent sessions and answer their questions
status: active
version: 0.2.0
rev: 0
page: FEAT.IMPL
slot: features
order: 2
source: [SRC-2#UC-IMPL-04, SRC-2#UC-IMPL-05, SRC-2#UC-IMPL-12, SRC-9#needs-attention]
requires: [F-SUITE-1]
hash: 2eb6adb9a8bd
---

G1: A developer keeps agents moving: sees every session and delegated run that works on the project, and answers the questions they park.
C1: Running agent sessions and delegated runs are listed with their issue, state and age; those waiting for a person or failed are marked.
C2: A question an agent parked on an issue is shown with the context it needs and answered in one step; the answer is recorded as a comment by the person and the issue returns to review.
C3: A delegated run that stopped for input is answered and resumes.
C4: A session can be attached to, stopped, and resumed after an interruption; stale queue entries are shown as stale.
AC1: A session whose agent waits for the person is marked waiting within five seconds and appears in the inbox (UC-2).
AC2: Every issue at needs-clarification shows its question and the agent that asked it (UC-1).
AC3: An answer is recorded as a comment under the person's alias and role, and the issue is set to feedback-provided; the issue shows that its review is next (UC-1).
AC4: An answer to a delegated run reaches the run exactly as written, and the run's state leaves needs-input (UC-2).
AC5: A queue entry whose owner process is gone is shown as stale with the action that resumes it (UC-2).
AC6: The app never types into a permission or trust prompt of a session; the prompt stays visible for the person (UC-2).
A1: F-SUITE-1
N1: Sessions themselves, their dock and their start dialog belong to the shared agent-session feature of the suite; this feature adds what the implementation stage needs from them.
