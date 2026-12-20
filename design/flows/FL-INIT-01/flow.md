---
id: FL-INIT-01
title: Initialize a product
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
serves: [F-INIT-1]
realizes: [UC-INIT-01, UC-INIT-02, UC-INIT-03]
hash: 36b3cb6d13da
pins: [definition@0.2.0]
---

N1: start "New product" [SCR-INIT-01] → N2
N2: action "Choose layout: federated, consolidated or standalone" [SCR-INIT-01] → N3
N3: action "Answer kind, language, platform, template and design tier" [SCR-INIT-01] → N4
N4: agent "Dry run: sio init without --apply" [SCR-INIT-01] → N5
N5: decision "Plan has errors?" → N2 "yes" | N6 "no"
N6: gate "Confirm the plan (Initialize gate)" [DLG-GATE-01] → N7 "confirmed" | N11 "declined"
N7: agent "Apply: sio init --apply" [SCR-INIT-01] → N8
N8: decision "Forge: create, connect or stay local?" → N9 "create or connect" | N10 "local"
N9: action "Create or connect the forge repositories" [SCR-SET-03] → N10
N10: end "Projects appear in the sidebar" [SCR-SHELL-02]
N11: end "Nothing written"
