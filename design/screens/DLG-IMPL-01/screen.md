---
id: DLG-IMPL-01
title: Accept batch
status: active
version: 0.1.2
rev: 3
maturity: draft
area: IMPL
kind: Sheet
serves: [F-IMPL-1]
satisfies: [F-IMPL-1.AC3, F-IMPL-1.AC4]
uses: [PAT-1, APP-2]
source: [SRC-2#DLG-IMPL-01]
over: SCR-IMPL-01
hash: 7a9101a71e3b
pins: [definition@0.2.0]
refs: [F-12, SCR-IMPL-01]
---

E1: Batch issues | the issues of the batch with requirement, priority, dependencies and wave | each can be ticked or unticked; an issue's title opens its detail
E2: Agent statement | the queue-analyst agent's statement of open questions | quoted; when it lists a question the primary button is disabled
E3: Accept batch | the primary button | plans each ticked issue in dependency order and comments who accepted, then closes
S1: state open-question: the statement lists a question → Accept batch is disabled; the hover quotes the question
S2: state partial: some issues cannot be planned → they are listed with reasons after the others were planned
I1: entry: Accept batch… on a batch band (SCR-IMPL-01); ⌘↩ accepts when enabled; Esc cancels
A1: The sheet is read as 'Accept batch, 4 issues for F-12, no open questions'
