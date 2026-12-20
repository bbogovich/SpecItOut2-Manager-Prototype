---
id: UC-SESS-02
title: See what every agent is doing
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
persona: [PER-DEV, PER-SOLO, PER-PROTO]
serves: [F-SESS-2]
realizes: [F-SESS-2.UC-1]
satisfies: [F-SESS-2.AC1, F-SESS-2.AC2, F-SESS-2.AC3, F-SESS-2.AC4]
screens: [SCR-SESS-01, SCR-SESS-02, SCR-SHELL-01]
source: [SRC-9#activity, SRC-9#stall, SRC-2#UC-IMPL-05]
hash: 565eb6c8fb80
pins: [definition@0.2.0]
---

G1: See at a glance, in any app, which agents work, which wait for me, which are idle and which failed.
P1: At least one session runs in the workspace.
T1: The person looks at the Agents section of the sidebar or opens the agent dock (⌃`); or an agent changes state and its dot changes.
S1: The Agents section lists every session of the workspace, each with a dot: green working, amber flashing waiting for you, gray idle, red failed (SCR-SHELL-01).
S2: The dock shows the same dots on its tabs, and the header of the selected tab shows project, issue, model, time in state and cost (SCR-SESS-01).
S3: The person opens Agents (⌥⌘G) for the full list: app, project, task, state, since and tokens (SCR-SESS-02).
S4: The person sorts or filters by state, selects a row to see the session's last events and Show or Stop it.
X1: S1 — a session's hooks are not reporting → its dot is drawn hollow with "estimated" in the tooltip and the list; the state is inferred from output (UXR-SESS-002).
X2: S1 — a session is working but silent for the stall time → its dot shows a warning mark and the row says "no activity for 12 min".
X3: S3 — no sessions → "No agents running" with Start agent… .
O1: Nothing is written; the state shown is always the latest hook report.
K1: None.
W1: `sio-delegate runs` lists delegated runs with their status; for interactive sessions there is no command; each session's own terminal shows its state.
