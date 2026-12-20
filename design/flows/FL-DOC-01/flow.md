---
id: FL-DOC-01
title: Annotation to issue or draft
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
serves: [F-DOC-2, F-DOC-3]
realizes: [UC-DOC-03, UC-DOC-04]
hash: 93bbe20145fd
pins: [definition@0.2.0]
---

N1: start "Annotate a passage" [SCR-DOC-01] → N2
N2: action "Choose the kind and target in the composer" [DLG-DOC-01] → N3
N3: decision "File directly or ask an agent to draft?" → N4 "file" | N6 "draft"
N4: action "Run the issue or notes client with the anchor" → N5
N5: end "Issue or note filed; annotation shows its chip"
N6: agent "Agent drafts pages from the request file" [SCR-SESS-01] → N7
N7: action "Compare draft with the current page" [SCR-DOC-03] → N8
N8: decision "Accept, revise or discard?" → N9 "accept" | N6 "revise" | N10 "discard"
N9: action "File the change as an issue with the diff" → N5
N10: end "Draft deleted; annotations back to draft"
