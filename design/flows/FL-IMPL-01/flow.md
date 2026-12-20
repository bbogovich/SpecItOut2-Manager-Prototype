---
id: FL-IMPL-01
title: An issue through the queue
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
serves: [F-IMPL-1, F-IMPL-2, F-REV-1]
realizes: [UC-IMPL-02, UC-IMPL-03, UC-IMPL-04, UC-REV-06]
source: [SRC-2#UC-IMPL-03]
hash: 3fdbb7687d0d
pins: [definition@0.2.0]
---

N1: start "Issue at ready" [SCR-IMPL-01] → N2
N2: action "Accept batch; planned queue entry" [DLG-IMPL-01] → N3
N3: action "Dispatch and start a clean session" [DLG-SESS-01] → N4
N4: agent "Failing tests first" [SCR-SESS-01] → N5
N5: agent "Implement, update documents, challenger checks" [SCR-SESS-01] → N6
N6: decision "Needs clarification?" → N7 "yes" | N9 "no"
N7: action "Person answers the question" [DLG-IMPL-02] → N8
N8: agent "issue-reviewer returns the issue to ready" → N3
N9: action "Entry done; issue at in-review" [SCR-IMPL-02] → N10
N10: gate "Approve the work-item review" [DLG-GATE-01] → N11
N11: agent "sdd-verify merges; issue verified" → N12
N12: action "Developer closes the issue as completed" [SCR-IMPL-02] → N13
N13: end "Issue closed"
