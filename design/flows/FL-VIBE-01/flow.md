---
id: FL-VIBE-01
title: From a prompt to built code
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
serves: [F-VIBE-2, F-VIBE-3, F-VIBE-4]
realizes: [UC-VIBE-02]
hash: 4ccc579e25e6
pins: [definition@0.2.0]
---

N1: start "Prompt typed" [SCR-VIBE-02] → N2
N2: agent "Classify: feature, change, bug, refactor or question" → N3
N3: decision "Clear enough to specify?" → N4 "yes" | N5 "no"
N4: agent "Define, then design when there is a UI, then specify with TC-n" → N6
N5: action "Answer the question in the chat" → N2
N6: agent "File issues at ready quoting the prompt" → N7
N7: action "Enqueue --plan" [SCR-VIBE-01] → N8
N8: action "Play; run next" [SCR-VIBE-01] → N9
N9: agent "Fresh implementer takes the issue" → N10
N10: decision "Tests pass, documents check, commits made?" → N11 "yes" | N12 "no"
N11: end "Issue closed; documents as built"
N12: decision "Parked a question?" → N13 "yes" | N15 "no"
N13: action "Answer the question" [DLG-VIBE-01] → N14
N14: action "Comment, feedback-provided, ready, enqueue --plan" → N8
N15: end "Entry failed with its reason"
