---
id: DLG-DEF-03
title: Hold or withdraw work item
status: active
version: 0.1.2
rev: 3
maturity: draft
area: DEF
kind: Sheet
serves: [F-DEF-4]
satisfies: [F-DEF-4.AC1, F-DEF-4.AC2, F-DEF-4.AC3]
uses: [PAT-1, PAT-5]
over: SCR-DEF-02
source: [SRC-2#DLG-DEF-03]
hash: 8508fd42e6e5
pins: [definition@0.2.0]
refs: [DLG-CMN-03, SCR-DEF-01, SCR-DEF-02]
---

E1: Mode | Put on hold or Withdraw | hold needs a reason and may take a date for a reminder; withdraw needs a reason
E2: Reason | free text | required in both modes; recorded as a comment with the acting role
E3: Consequences | the item's open downstream issues, queue entries and merged changes | read-only list; each issue shows the state it will leave; merged changes are marked in red with their commit
E4: Primary action | Put on hold or Withdraw… | Withdraw… opens a confirmation (DLG-CMN-03) that counts the issues and changes; hold acts at once
S1: state locked-issue: a downstream issue is held by a running queue entry → the list says so and offers to cancel the entry as part of the action
S2: state failed: a command failed part way → the sheet lists what was done and what was not, with Retry for the rest (PAT-5)
I1: entry: Put on hold… or Withdraw… in a card's context menu (SCR-DEF-01) or the Item menu of the feature detail (SCR-DEF-02)
I2: Resume is a menu item on a held card; it acts at once and restores the previous labels
A1: The consequences are read before the primary action; the destructive action is not the default button
