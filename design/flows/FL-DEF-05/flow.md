---
id: FL-DEF-05
title: File a change request
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
serves: [F-DEF-1, F-DEF-2]
realizes: [UC-DEF-05, UC-DEF-07]
source: [SRC-2#FL-DEF-05, SRC-2#UC-DEF-05]
hash: ed14cba85936
pins: [definition@0.2.0]
---

N1: start "Owner on the feature detail" [SCR-DEF-02] → N2
N2: action "Change request… opens the sheet" [DLG-DEF-02] → N3
N3: decision "Kind?" → N4 "additive" | N5 "revision"
N4: action "Summary, why, priority; acceptance optional" [DLG-DEF-02] → N8
N5: action "Pick the superseded criteria" [DLG-DEF-02] → N6
N6: decision "At least one superseded?" → N4 "yes" | N7 "no"
N7: action "File is disabled: a revision must name what it supersedes" [DLG-DEF-02] → N5
N8: decision "sio succeeded?" → N9 "yes" | N10 "no"
N9: action "F-12.CR-2 appears in New, drafting" [SCR-DEF-01] → N11
N10: action "Error in the sheet; Retry" [DLG-DEF-02] → N8
N11: agent "definition-author drafts wording; definition-reviewer comments" [SCR-SESS-01] → N12
N12: action "Owner reads the draft; ready is in the Inbox" [SCR-DEF-02] → N13
N13: decision "Decision?" → N14 "approve" | N11 "request changes" | N16 "withdraw"
N14: gate "Define gate: shows the suspects it will raise" [DLG-GATE-01] → N15
N15: agent "Apply change set; definition version moves; hand-off; suspects raised" [SCR-SESS-01] → N17
N16: end "Withdrawn (UC-DEF-12)" [DLG-DEF-03]
N17: end "Change request approved and applied"
