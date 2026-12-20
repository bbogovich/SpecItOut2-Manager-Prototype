---
id: FL-DEL-01
title: Release
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
serves: [F-DEL-1, F-DEL-2]
realizes: [UC-DEL-06, UC-DEL-01, UC-DEL-02, UC-DEL-03]
source: [SRC-2#UC-DEL-03]
hash: c384509f0897
pins: [definition@0.2.0]
---

N1: start "Accepted work items exist" [SCR-DEF-07] → N2
N2: action "Assemble the release candidate" [SCR-DEF-07] → N3
N3: agent "release-scribe checks readiness and drafts notes" [SCR-SESS-01] → N4
N4: decision "Any blocker?" → N5 "yes" | N6 "no"
N5: action "Resolve or override the blocker" [SCR-DEF-07] → N3
N6: action "Read and adjust the notes" [SCR-DEF-07] → N7
N7: gate "Release gate: go or no-go" [DLG-GATE-01] → N8
N8: decision "Decision?" → N9 "go" | N2 "no-go"
N9: action "Record the release and tag the version" [SCR-DEF-07] → N10
N10: end "Release recorded and tagged"
