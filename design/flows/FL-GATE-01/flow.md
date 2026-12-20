---
id: FL-GATE-01
title: Decide a gate
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GATE
serves: [F-GEN-1]
realizes: [UC-GATE-01, UC-NAV-08]
hash: fd9c8ff8cff1
pins: [definition@0.2.0]
---

N1: start "Open the gate sheet" [DLG-GATE-01] → N2
N2: decision "Is the evidence present?" → N4 "yes" | N3 "no"
N3: end "Approve is not offered; the sheet says what to produce"
N4: decision "Is the evidence hash still current?" → N6 "yes" | N5 "no"
N5: action "Reload the evidence; show Changed meanwhile" [DLG-GATE-01] → N2
N6: gate "Approve, Request changes or Reject (reason)" [DLG-GATE-01] → N7
N7: decision "Did the recording succeed?" → N9 "yes" | N8 "no"
N8: action "Name the failed command; Retry or Show log" [DLG-CMN-04] → N6
N9: decision "Does the next gate fall to the same person and follow from this one?" → N10 "yes" | N11 "no"
N10: action "Continue with the next numbered step" [DLG-GATE-01] → N2
N11: end "Decision recorded with person and role"
