---
id: DLG-SET-03
title: Enable plugin for project
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-2]
satisfies: [F-SET-2.AC4, F-SET-2.AC5]
uses: [PAT-5]
over: SCR-SET-02
source: [SRC-2#DLG-SET-03]
hash: 6272fe307931
pins: [definition@0.2.0]
refs: [DLG-CMN-04]
---

E1: Finding | the project's `kind` and its `enabledPlugins` | names the plugin required and what is enabled now
E2: Change | the exact diff to `.claude/settings.json`, and to `~/.claude/settings.json` when a plugin is enabled at user level | read-only; the user-level part has its own tick box
E3: Effect note | the project's running sessions | says the change takes effect in a new session; running sessions are listed
E4: Agreement | a tick box | Apply stays disabled until it is ticked
E5: Apply | the diff | writes the file(s); declining leaves them untouched
S1: state mixed kind: `kind` mixes prototype with another kind → no change is offered; the sheet explains why
S2: state write failed: the file cannot be written → the error with Show file (DLG-CMN-04)
I1: entry: the Fix plugin button in the Workspace manager, Add projects or the sidebar; Esc cancels
