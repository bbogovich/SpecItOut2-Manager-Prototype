---
id: SCR-CST-01
title: Cost report
status: active
version: 0.1.2
rev: 2
maturity: draft
area: CST
kind: View
serves: [F-CST-1, F-SESS-5]
satisfies: [F-CST-1.AC1, F-CST-1.AC2, F-CST-1.AC3, F-CST-1.AC4]
uses: [APP-6]
source: [SRC-2#SCR-RPT-01]
hash: d511f0a375b6
pins: [definition@0.2.0]
refs: [DLG-CMN-04, UC-SESS-06]
---

E1: Controls | the cost client's dimensions | By requirement, issue, task, model or agent; period; Export CSV
E2: Table | `sio-cost report --by <dimension>` | rows with tokens, requests and the price when pricing is configured; a row opens the issue or requirement
E3: Total | the sum of the table | tokens and price; names where pricing comes from
S1: state no data: nothing recorded → "No cost recorded yet" with the plugin command that records it
S2: state no pricing: no `pricing` in the settings → no price column; a note says how to set it
S3: state stale: the client failed → banner with the command and Retry (DLG-CMN-04)
I1: entry: Reports in the sidebar; Open cost report from a session (UC-SESS-06)
A1: Table columns are labelled; totals are announced
