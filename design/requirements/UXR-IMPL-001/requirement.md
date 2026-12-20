---
id: UXR-IMPL-001
title: One issue per clean agent session
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
serves: [F-IMPL-1]
applies_to: [SCR-IMPL-01, DLG-SESS-01]
source: [SRC-2#UC-IMPL-03]
hash: 595722aa3e69
pins: [definition@0.2.0]
---

C1: Every issue the app runs MUST start a new agent session; a session MUST NOT be reused for a second issue or kept after its entry finishes.
C2: The session's hand-off MUST carry the issue number and the run id returned by the queue, never an environment value from another session.
C3: The app MUST NOT send a prompt for one issue into a session that holds another.
C4: A Start queue run SHOULD end each session before the next begins and MUST stop at the first question or failure.
V1: Start a queue of three issues; three sessions are listed, each with one issue and a distinct run id, and none shares a transcript.
V2: Fail the second issue; the third is not started.
