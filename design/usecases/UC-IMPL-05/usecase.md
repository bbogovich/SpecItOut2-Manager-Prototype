---
id: UC-IMPL-05
title: Supervise running and delegated sessions
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
persona: [PER-DEV]
serves: [F-IMPL-2]
realizes: [F-IMPL-2.UC-2]
satisfies: [F-IMPL-2.AC1, F-IMPL-2.AC4, F-IMPL-2.AC5, F-IMPL-2.AC6]
source: [SRC-2#UC-IMPL-05]
actors: [delegates]
screens: [SCR-SESS-02, SCR-SESS-01, DLG-SESS-01]
hash: 897ae5a9a972
pins: [definition@0.2.0]
---

G1: See the state of every agent session and delegated run working on the project and act on the ones that need the person.
P1: At least one agent session or delegated run exists, or the queue has active entries.
T1: The person opens Sessions (⌘2), clicks an amber or red dot in the sidebar's Agents section, or opens the dock (⌃`).
S1: Sessions lists each running session and delegated run with its issue chip, task, state dot, age and queue entry state; waiting and failed ones come first (SCR-SESS-02).
S2: The person selects a row; the detail shows the task, the issue, the last lines of the session, the queue entry and the cost so far (SCR-SESS-02).
S3: The person clicks Attach; the session opens as a tab in the dock where the person can read it and answer in the terminal (SCR-SESS-01).
S4: For a delegated run at needs-input the person writes the answer in the row's detail; the app writes it to the run and the run resumes (UC-IMPL-12).
S5: For a stale entry, whose run's process is gone, the row offers Resume; the person starts a new session on the issue (UC-IMPL-03).
S6: The person clicks Stop on a running session and confirms; the app cancels its queue entry with the reason 'stopped by person'.
X1: S1 — nothing runs → 'No agents running'; the next actions from the queue are listed (UC-IMPL-11).
X2: S1 — no delegation is configured → the delegated-runs group is not shown.
X3: S6 — the session may have uncommitted changes in the worktree → the confirmation says so and offers Open worktree; the entry is cancelled only after confirmation.
X4: S3 — the session waits at a permission prompt → the prompt stays visible in the terminal; the app sends no keystroke to answer it.
O1: Cancelled and resumed entries are recorded with the actor and reason; answered delegated runs have the answer file written.
K1: Run control changes the queue's entries only; it never changes an issue's label.
W1: `sio issues queue --state active`, `sio-delegate runs`, `sio issues resume`, `sio issues cancel --run <run> --reason …`.
