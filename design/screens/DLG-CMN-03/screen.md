---
id: DLG-CMN-03
title: Confirm a consequential action
status: active
version: 0.1.2
rev: 3
maturity: draft
area: CMN
kind: Sheet
serves: [F-GEN-1]
satisfies: [F-GEN-1.AC1]
uses: [PAT-1]
source: [SRC-2#DLG-CMN-03]
hash: 3003a095a372
pins: [definition@0.2.0]
refs: [DLG-CMN-04, UC-DEF-12, UC-SET-10]
---

E1: Action and target | the action in words and the item it applies to, as an ID chip | read-only; the action's name is the button's name
E2: Consequences | what will change, what will not, and anything that cannot be reversed, one line each | read-only; the last line says whether the action can be undone
E3: Reason | text | required when the action is a withdrawal or removal; optional otherwise
E4: Confirm | the action named in the button, never "OK" | the primary action unless the action is destructive, where it is shown in red and Cancel is the default (Return)
E5: Cancel | closes without doing anything | Esc
S1: state running: the command is running → controls locked with a progress line
S2: state failed: the command failed → a banner names it with Retry and Show log (DLG-CMN-04)
I1: entry: any action that closes, withdraws or removes something (UC-DEF-12 withdraw a work item, UC-SET-10 remove a project) and any action that cannot be undone and is not a gate
I2: Return confirms unless the action is destructive; Esc cancels
A1: The sheet is announced with the action and target; the irreversible line is read before the buttons
