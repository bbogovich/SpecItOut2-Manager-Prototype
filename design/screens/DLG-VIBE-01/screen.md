---
id: DLG-VIBE-01
title: Answer a parked question
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: Sheet
serves: [F-VIBE-4]
satisfies: [F-VIBE-4.AC1, F-VIBE-4.AC2, F-VIBE-4.AC3]
uses: [APP-3, PAT-1]
over: SCR-VIBE-01
source: [SRC-4#vibe-answer]
hash: 51a9ae2601cd
pins: [definition@0.2.0]
---

E1: Question | the agent's comment on the issue | read-only; links to the cited documents
E2: Options | the options the agent offered | one choice; none is preselected when the agent had no preference
E3: Detail | free text | added to the answer
E4: Answer and re-queue | records the comment, sets feedback-provided then ready and queues the issue again | disabled until an option or text is given
S1: state answered meanwhile: someone answered → "Answered 2 min ago by ben"; Close only (PAT-9)
I1: entry: the Inbox row "Answer #44", a failed entry in the Run view, or a notification
I2: ⌘↩ answers; Esc closes
A1: The question is read first, then the options
