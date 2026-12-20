---
id: FL-NAV-02
title: Work the inbox
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
serves: [F-NAV-1]
realizes: [UC-NAV-02, UC-NAV-08]
hash: 00b6bdaa279d
pins: [definition@0.2.0]
---

N1: start "Open the Inbox" [SCR-SHELL-06] → N2
N2: decision "Does a decision wait on the acting role?" → N3 "yes" | N12 "no"
N3: action "Select the oldest row; read its evidence" [SCR-SHELL-04] → N4
N4: decision "Does this app own the decision?" → N5 "yes" | N8 "no"
N5: decision "Is it a question an agent parked?" → N6 "yes" | N7 "no"
N6: agent "Answer in the agent's session" [SCR-SESS-01] → N11
N7: gate "Decide it" [DLG-GATE-01] → N11
N8: decision "Is the owning app installed?" → N9 "yes" | N10 "no"
N9: action "Open in the owning app" [SCR-SHELL-06] → N11
N10: action "Read it here; copy the command that does the work" [SCR-SHELL-04] → N11
N11: decision "Does another decision wait?" → N3 "yes" | N12 "no"
N12: end "Nothing waits on you"
