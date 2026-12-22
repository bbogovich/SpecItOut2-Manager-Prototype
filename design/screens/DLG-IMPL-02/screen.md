---
id: DLG-IMPL-02
title: Answer clarification
status: active
version: 0.1.2
rev: 3
maturity: draft
area: IMPL
kind: Sheet
serves: [F-IMPL-2]
satisfies: [F-IMPL-2.AC2, F-IMPL-2.AC3]
uses: [PAT-1, PAT-4, APP-2]
source: [SRC-2#DLG-IMPL-02]
over: SCR-IMPL-01
hash: c0c3ceb9b6b1
pins: [definition@0.2.0]
refs: [SCR-IMPL-01, SCR-SESS-02]
---

E1: Question | the agent's question comment and the agent that asked | read-only; requirements it cites are chips
E2: Issue context | the issue's body and spec references | collapsible
E3: Answer | a text field | plain text; Send answer is enabled when it is not empty
E4: Send answer | the primary button | adds the comment under the person's actor and sets feedback-provided
S1: state changed: the issue is no longer at needs-clarification → the sheet shows what changed and the answer already given
I1: entry: Answer… on an amber row (SCR-IMPL-01) or on a waiting session (SCR-SESS-02); ⌘↩ sends; Esc cancels and keeps the draft
A1: The sheet is read as 'Answer the question on issue 57 from the implementer'
