---
id: UC-SET-09
title: Enable the plugin for a project that lacks it
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-2]
realizes: [F-SET-2.UC-2]
satisfies: [F-SET-2.AC4, F-SET-2.AC5]
screens: [DLG-SET-03, DLG-CMN-04]
source: [SRC-2#UC-SET-09]
hash: 927537e7ee72
pins: [definition@0.2.0]
---

G1: Make a project use exactly the plugin its kind requires, with the person's consent to the exact change.
P1: A project has `.specitout/sdd.json` and a plugin flag: the required plugin is missing, both are enabled, or one is enabled at user level.
T1: The person clicks the flag in the sidebar, in the Workspace manager or in Add projects (SCR-SET-02, DLG-SET-02).
S1: Enable plugin for project opens with the project, its kind, the plugin required (`vibeitout@specitout-plugins` for kind prototype, `specitout@specitout-plugins` for any other kind) and the problem found (DLG-SET-03).
S2: The sheet shows the exact change to `.claude/settings.json` as a diff: the plugin to enable and, if both were enabled, the one to remove; a user-level enable is shown as a change to `~/.claude/settings.json` that needs its own checkbox (DLG-SET-03).
S3: The sheet states that the change takes effect in a new agent session and that sessions already running keep their plugin (DLG-SET-03).
S4: The person ticks 'I agree to this change' and clicks Apply (DLG-SET-03).
S5: The file is written; the flag disappears; running sessions of the project are listed with Restart (DLG-SET-03).
X1: S2 — the project's `kind` is a list that mixes `prototype` with another kind → no change is offered; the sheet explains that a project has one workflow and links to the manifest.
X2: S4 — the person clicks Cancel → nothing is written and the flag stays.
X3: S5 — the file cannot be written or is not valid JSON → the error is shown with Show file (DLG-CMN-04).
X4: S2 — the project is a SpecItOut project but its marketplace is not registered at user level → the sheet shows the command that registers it, as its own step.
O1: The project's settings enable exactly the required plugin and not the other; the change is not committed unless the person chooses 'Commit with message'.
K1: The agreement checkbox is the consent; the app never changes plugin settings silently.
W1: Edit `.claude/settings.json` so `enabledPlugins` has `specitout@specitout-plugins` (or `vibeitout@specitout-plugins` for a prototype) and not the other; start a new session.
