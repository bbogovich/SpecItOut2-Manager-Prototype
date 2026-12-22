---
id: SCR-IMPL-02
title: Issue detail
status: active
version: 0.1.2
rev: 2
maturity: draft
area: IMPL
kind: Pane
serves: [F-IMPL-3]
satisfies: [F-IMPL-3.AC1, F-IMPL-3.AC2, F-IMPL-3.AC3]
uses: [PAT-4, PAT-2, APP-2]
source: [SRC-2#SCR-IMPL-02]
hash: d2cced8842d4
pins: [definition@0.2.0]
refs: [SCR-DOC-01, SCR-IMPL-01, SCR-REV-03, SCR-TRC-01, UC-IMPL-13]
---

E1: Header | the issue: number, title, type, label, priority, queue entry | label pill and entry state as text; the primary action is the issue's next action
E2: Trace chips | the issue's links, requirement references and work item | each chip opens its item in the doc viewer or trace (SCR-DOC-01, SCR-TRC-01)
E3: Specification references | `--spec-ref` citations at the version the issue cites | shown with title and version; a reference to a moved version is marked
E4: Comments | the issue's comments by person and agent, in order | read-only here; a comment box adds one under the person's actor
E5: Hand-off evidence | the agent's hand-off: tests failing then passing, the documents commit, the rescan, the challenger's result | missing parts are listed as missing, never hidden; commit and test rows open the diff (SCR-REV-03)
E6: Cost | `sio-cost report --by task` for the issue | tokens by task and model; money only when prices are configured
S1: state no evidence: the issue is before in-review → 'The agent has not handed off yet' with the session, if any
S2: state locked: an active queue entry holds the issue → edit, relabel and close are disabled with the holding run named
I1: entry: Return on a queue row (SCR-IMPL-01), a ⌘K quick open of an issue number, or a chip in any app (APP-7)
I2: Open worktree opens the issue's worktree in the person's editor, for a hand edit (UC-IMPL-13)
A1: Evidence rows are read as 'Tests failing before: 6 of 6; passing after: 6 of 6; documents commit present'
