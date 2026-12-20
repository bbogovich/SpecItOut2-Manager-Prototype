---
id: FL-ARC-01
title: The architect bridge
status: active
version: 0.1.0
rev: 0
maturity: draft
area: ARC
serves: [F-ARC-1, F-ARC-2]
realizes: [UC-ARC-15]
hash: 83d208c18684
pins: [definition@0.2.0]
---

N1: start "Design change ready" [SCR-ARC-01] → N2
N2: agent "Verdict drafted" → N3
N3: gate "Architect records the verdict" [DLG-ARC-01] → N4
N4: gate "Product Owner approves the design" [DLG-GATE-01] → N5
N5: action "Apply the change; hand off" → N6
N6: decision "Flagged for architect review?" → N7 "yes" | N11 "no"
N7: agent "Architect review runs" [SCR-ARC-04] → N8
N8: decision "Feedback needed?" → N9 "yes" | N10 "no"
N9: action "Send architecture feedback; agents correct" [DLG-ARC-03] → N7
N10: gate "Architect approves the requirements" [DLG-GATE-01] → N11
N11: end "Change set; spec-ready declared" [DLG-ARC-04]
