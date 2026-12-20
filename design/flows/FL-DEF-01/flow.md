---
id: FL-DEF-01
title: Capture and approve a feature
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
serves: [F-DEF-1, F-DEF-2]
realizes: [UC-DEF-01, UC-DEF-03, UC-DEF-15, UC-DEF-04]
source: [SRC-2#FL-DEF-01]
hash: 41ff58fd5d4d
pins: [definition@0.2.0]
---

N1: start "Product owner files a brief" [DLG-DEF-01] → N2
N2: action "File feature (issue at triage)" [DLG-DEF-01] → N3
N3: agent "definition-author drafts; definition-reviewer comments" [SCR-SESS-01] → N4
N4: decision "Clarification markers?" → N5 "yes" | N7 "no"
N5: action "Owner answers the markers" [SCR-DEF-02] → N6
N6: agent "Author revises the draft and returns it to ready" [SCR-SESS-01] → N4
N7: action "Owner reads the draft against the approved wording" [SCR-DEF-02] → N8
N8: decision "Decision?" → N9 "approve" | N3 "request changes" | N13 "reject"
N9: gate "Define gate: approve" [DLG-GATE-01] → N10
N10: agent "Apply: sio change apply moves the definition version" [SCR-SESS-01] → N11
N11: agent "sio handoff files design and specification issues" → N12
N12: end "Defined; design and specification issues exist"
N13: end "Rejected; closed as not planned"
