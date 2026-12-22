---
id: SCR-VIBE-01
title: "Prototype window: Run view"
status: active
version: 0.1.2
rev: 2
maturity: draft
area: VIBE
kind: Window
serves: [F-VIBE-3]
satisfies: [F-VIBE-3.AC1, F-VIBE-3.AC2, F-VIBE-3.AC3, F-VIBE-3.AC4, F-VIBE-3.AC5, F-VIBE-3.AC6]
uses: [APP-3, APP-6, ST-5, ST-7, PAT-2]
source: [SRC-4#16]
hash: b751df47d677
pins: [definition@0.2.0]
refs: [SCR-SESS-01, UC-VIBE-09, UXR-VIBE-002]
---

E1: Queue | entries with issue, title, milestone and state (planned, waiting, in-progress, done, failed) | in plan order; failed rows show their reason; selecting a row shows it in the inspector
E2: Run controls | run state stopped, playing, pausing or interrupted, with run id and start time | Play (⌥⌘P), Pause, Stop; Play is disabled when frozen or when nothing is planned
E3: Health chip | code status from the health check: green, yellow or red | click opens the Health view (⌘4); red holds features back
E4: Held back | planned feature entries held by health, with the reason | refactor entries still run; Continue anyway restarts Play with red allowed
E5: Runner inspector | the selected entry's issue, its runner session and the floors | Open the runner opens its tab in the dock
S1: state stopped: no run → "Stopped"; Play offered; the queue shows planned entries
S2: state interrupted: the app or machine stopped during a run → banner "Interrupted at 14:31" with Inspect worktrees, then Resume (PAT-9)
S3: state frozen: graduated → "Frozen at proto-v0.9.0"; no controls; the queue is read-only (UXR-VIBE-002)
S4: state empty: no entries → "Nothing queued" with Prompt a change
S5: state failed: an entry failed → row in red with the reason; the Inbox gains a row if the reason is clarification
I1: entry: ⌘2, the prototype in the sidebar, or the deep link `vibeitout://open?project=…&id=#41` (APP-7)
I2: Play runs the next planned entry in a fresh runner session; the dock gains the tab "Runner · #41" (SCR-SESS-01)
I3: A five-line status strip shows state, queue, health, audit and changes; each line links to the queue, Health or Site (UC-VIBE-09)
A1: Rows are read as "Issue 41, shot list sorted by scene, in progress, milestone S1"
