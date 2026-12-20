---
id: FL-VIBE-02
title: Graduation
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
serves: [F-VIBE-6]
realizes: [UC-VIBE-10]
hash: b93b76b9dd85
pins: [definition@0.2.0]
---

N1: start "Graduate…" [SCR-VIBE-04] → N2
N2: action "vio graduate --check" [DLG-VIBE-02] → N3
N3: decision "Gaps?" → N4 "yes" | N5 "no"
N4: action "Fix, or record known gaps" [DLG-VIBE-02] → N5
N5: gate "Person records the graduation decision" [DLG-VIBE-02] → N6
N6: action "vio run stop" → N7
N7: action "vio graduate --freeze --apply" → N8
N8: action "vio graduate --to … --apply: init SpecItOut projects" → N9
N9: end "Prototype frozen; the new projects open in SpecItOut and BuildItOut"
