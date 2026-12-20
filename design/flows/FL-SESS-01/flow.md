---
id: FL-SESS-01
title: Start an agent session
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
serves: [F-SESS-1, F-SESS-3, F-SESS-4]
realizes: [UC-SESS-01]
hash: dbe5ff502c19
pins: [definition@0.2.0]
---

N1: start "Start agent on an item" [DLG-SESS-01] → N2
N2: decision "Plugin enabled as the project's kind needs?" → N3 "yes" | N4 "no"
N3: decision "Folder trusted by Claude?" → N6 "yes" | N5 "no"
N4: action "Show the exact settings change; do not start" [DLG-CMN-04] → N1
N5: action "Start claude; show: waiting for you to answer in the terminal" [SCR-SESS-01] → N5a
N6: N5a: decision "Person answered the trust question?" → N6 "yes" | N5a "not yet"
N6: action "Write the prompt file" → N7
N7: action "Start claude in the project folder and tell it to read the file" [SCR-SESS-01] → N8
N8: agent "Hooks report working; agent runs the skill" → N9
N9: decision "Agent needs the person?" → N10 "yes" | N11 "no"
N10: gate "Waiting for you: signal, person answers in the terminal" [SCR-SESS-01] → N8
N11: decision "Agent finished?" → N12 "yes" | N8 "no"
N12: end "Result recorded: item state, tokens and cost"
