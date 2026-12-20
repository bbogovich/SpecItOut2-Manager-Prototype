---
id: FL-SET-01
title: First launch
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
serves: [F-SET-1, F-SET-2]
realizes: [UC-SET-01, UC-SET-02, UC-SET-03, UC-SET-09, UC-SET-05]
hash: 2c74c8090991
pins: [definition@0.2.0]
---

N1: start "App opens for the first time" [SCR-SET-01] → N2
N2: action "Check prerequisites" [SCR-SET-01] → N3
N3: decision "Prerequisites ok?" → N5 "yes" | N4 "no"
N4: action "Fix each row with consent, check again" [SCR-SET-01] → N3
N5: decision "Workspace exists?" → N8 "yes" | N6 "no"
N6: action "Create the workspace" [DLG-SET-01] → N7
N7: action "Scan and add projects" [DLG-SET-02] → N8
N8: decision "Project found and added?" → N9 "yes" | N13 "no"
N9: decision "Plugin enabled correctly for each?" → N11 "yes" | N10 "no"
N10: action "Enable the right plugin with consent" [DLG-SET-03] → N11
N11: decision "Forge connected?" → N14 "yes" | N12 "no"
N12: action "Add account, store token in the Keychain, set the project forge" [SCR-SET-03] → N14
N13: action "Initialize a product or a prototype" [SCR-INIT-01] → N9
N14: end "Workspace ready: the inbox opens" [SCR-SHELL-06]
