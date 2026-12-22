---
id: DLG-SESS-01
title: Start agent session
status: active
version: 0.1.2
rev: 4
maturity: draft
area: SESS
kind: Sheet
serves: [F-SESS-1, F-SESS-4]
satisfies: [F-SESS-1.AC3, F-SESS-1.AC4, F-SESS-4.AC1, F-SESS-4.AC3]
uses: [APP-6]
over: SCR-SESS-01
source: [SRC-8#role-sessions, SRC-8#hand-off, SRC-2#DLG-IMPL-03]
hash: 11a44a1bce33
pins: [definition@0.2.0]
refs: [DLG-CMN-04, FL-SESS-01, UC-DOC-04, UC-SESS-01]
---

E1: Item | the issue, feature or annotation batch the work is on | read-only chip and title; none when the person starts a free session
E2: Skill or agent | the plugin skills the item's stage allows | defaults to the stage's skill; changing it rewrites the prompt
E3: Project folder | the project's path from the workspace | read-only; never the home folder (UC-SESS-01 X3)
E4: Permission mode | ask, accept edits, plan | defaults per role (reviewer: ask, edits blocked; implementer: the person's last choice for the project); "bypass" is not offered
E5: Model | the delegation models of `~/.claude/specitout.json` | defaults to the model configured for the agent
E6: Trust and plugin check | `hasTrustDialogAccepted` of the folder (read only) and the project's `.claude/settings.json` | trusted and the right plugin → ticks; not trusted → "Claude will ask you in the terminal"; wrong plugin → red text with the exact settings change and Start disabled
E7: Review prompt | the prompt file that will be written | opens it read-only beside the sheet
E8: Start | the choices above | writes the prompt file, starts the session, closes the sheet, opens the dock on it
S1: state wrong plugin: none, the other, or both plugins enabled → Start is disabled and the settings change is shown (DLG-CMN-04 for the failure to read)
S2: state untrusted: the folder is not yet trusted → Start is allowed; the session will wait for the person (FL-SESS-01)
S3: state running: a session for the same item is already running → "Already running" with Show instead of Start
I1: entry: Start agent… on an item in any app; Start agent session in the sidebar; Ask agent to draft… (UC-DOC-04)
I2: ⌘↩ starts; Esc closes without starting
A1: Fields are labelled; the check result is read as text, not colour
