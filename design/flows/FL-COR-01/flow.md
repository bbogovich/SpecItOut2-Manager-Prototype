---
id: FL-COR-01
title: A bug from triage to a verified fix
status: active
version: 0.1.0
rev: 0
maturity: draft
area: COR
serves: [F-COR-1, F-COR-2, F-TEST-2]
realizes: [UC-TEST-03, UC-COR-01, UC-COR-02, UC-COR-03, UC-COR-04]
source: [SRC-2#UC-COR-02]
hash: c6ebda44cac9
pins: [definition@0.2.0]
---

N1: start "Bug filed at triage" [DLG-TEST-01] → N2
N2: action "Triage: confirm, priority, work item" [SCR-COR-01] → N3
N3: action "Record diagnosis: layer at fault" [DLG-COR-01] → N4
N4: decision "Is the code the layer at fault?" → N9 "yes" | N5 "no"
N5: action "Raise upstream correction; bug waits at spec-gap" [SCR-COR-01] → N6
N6: gate "Correction approved upstream" [DLG-GATE-01] → N7
N7: action "Correction applied; bug returns to diagnosed" → N9
N9: action "Make ready; fix joins the queue" [SCR-IMPL-01] → N10
N10: agent "Fix implemented; issue in-review" [SCR-SESS-02] → N11
N11: gate "Approve the fix" [DLG-GATE-01] → N12
N12: action "Add regression item and run it" [SCR-TEST-02] → N13
N13: end "Bug verified and closed"
