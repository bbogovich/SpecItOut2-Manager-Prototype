---
id: DLG-VIBE-03
title: Prompt about this
status: active
version: 0.1.2
rev: 3
maturity: draft
area: VIBE
kind: Sheet
serves: [F-VIBE-5]
satisfies: [F-VIBE-5.AC4, F-VIBE-5.AC5]
uses: [APP-3, PAT-6]
over: SCR-VIBE-03
source: [SRC-4#16, SRC-10#annotations]
hash: c5ebd25ef68b
pins: [definition@0.2.0]
refs: [R-SHOT-004]
---

E1: Citation | the selected item and clause, or file and line range, with its text | read-only; Add another citation adds more
E2: Prompt text | free text | required
E3: Send to the chat session | types the citations and the text into the prototype's chat session | switches to the Prompt view
S1: state session busy: the chat session is handling another prompt → the prompt waits and is sent when it is idle
I1: entry: Prompt about this on a block or code line (⌥⌘A)
I2: ⌘↩ sends; Esc closes
A1: The citation is read as "About R-SHOT-004 clause C2"
