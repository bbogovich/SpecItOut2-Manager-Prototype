---
id: SCR-SET-02
title: Workspace manager
status: active
version: 0.1.1
rev: 1
maturity: draft
area: SET
kind: Window
serves: [F-SET-2]
satisfies: [F-SET-2.AC1, F-SET-2.AC3, F-SET-2.AC4, F-SET-2.AC6]
source: [SRC-2#SCR-SET-02]
hash: 2d38c27014b2
pins: [definition@0.2.0]
refs: [DLG-CMN-03, DLG-SET-01, DLG-SET-02, DLG-SET-03, SCR-INIT-01, SCR-SET-04]
---

E1: Workspace list | the suite's shared workspace store | one row per workspace with its project count; selecting one shows its projects; the same list is shown by every app
E2: Project list | the projects of the selected workspace, each read from `sdd.json` | a row shows name, a kind pill (definition, design, specification, implementation, prototype), the plugin state and, when flagged, a red Fix plugin… button that opens the enable sheet (DLG-SET-03)
E3: New workspace | the name and folder | opens the New workspace sheet (DLG-SET-01)
E4: Add projects and Initialize | a folder, or the wizard | Add projects opens DLG-SET-02; Initialize opens the wizard (SCR-INIT-01)
E5: Remove from workspace | the selected project | asks for confirmation (DLG-CMN-03); the repository is not touched
S1: state empty: no workspace → 'No workspace yet' with New workspace and Add projects
S2: state flagged: a project has a plugin flag → its row shows the flag and the sidebar shows a badge on the project
S3: state missing folder: a project's folder no longer exists → the row is dimmed with 'Folder not found' and Locate… and Remove
I1: entry: Window > Workspace manager (⌥⌘W) and File > Manage Workspaces; opens after the setup checklist
I2: double-click a project opens it in the app that owns its kind (APP-7); Project settings… opens the sheet (SCR-SET-04)
A1: Rows are read as 'CallSheet-macOS, implementation, plugin ok'; the flag is a button with the label 'Fix plugin for RunOfShow-Prototype'
