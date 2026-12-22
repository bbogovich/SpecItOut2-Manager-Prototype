---
id: SCR-SESS-02
title: Agents and session detail
status: active
version: 0.1.2
rev: 2
maturity: draft
area: SESS
kind: View
serves: [F-SESS-2, F-SESS-1, F-SESS-5]
satisfies: [F-SESS-2.AC4, F-SESS-1.AC1, F-SESS-5.AC2]
uses: [PAT-2, APP-6, ST-6]
source: [SRC-2#SCR-IMPL-03, SRC-9#sessions-list]
hash: 5319c61319ce
pins: [definition@0.2.0]
refs: [DLG-CMN-04, UC-SESS-04, UC-SESS-05, UC-SESS-06, UXQ-2]
---

E1: Sessions table | every session of the workspace, from every app and project | columns state, app, project, task, since, tokens; sortable; a waiting row flashes; rows from another app show the app that hosts it
E2: Session inspector | the selected session's last hook events, model, tokens and cost, transcript path | read-only; events are the hook reports, not screen text
E3: Actions | the selected session | Show attaches the dock to it (UC-SESS-04); Stop ends it after a confirmation (UC-SESS-05); Transcript opens it read-only (UC-SESS-06)
E4: State filter | the four states and "Waiting for you" | narrows the table; "Waiting for you" is remembered with the acting role
S1: state empty: no sessions → "No agents running" with Start agent…
S2: state estimated: hooks are not reporting for a row → its dot is hollow, "estimated"
S3: state host gone: the app that hosts a session quit while it keeps running → the row says "Running without a window" (UXQ-2)
S4: state stale: the registry cannot be read → banner naming the failed command with Retry and Show log (DLG-CMN-04)
I1: entry: Agents in the sidebar (⌥⌘G); "Agents" in the Library of SpecItOut; Show in Agents from the dock
I2: Return or double-click on a row is Show
I3: Delete is Stop; it always asks first
A1: Rows are read as "Waiting for you, VibeItOut, ShotList-Prototype, Run on issue 12, two minutes"
