---
id: DLG-SET-01
title: New workspace
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-2]
satisfies: [F-SET-2.AC1]
over: SCR-SET-02
source: [SRC-2#DLG-SET-01]
hash: 2e766cf9c5b8
pins: [definition@0.2.0]
refs: [DLG-SET-02]
---

E1: Name | free text | required and unique among workspaces
E2: Projects folder | a folder chosen with the system panel | optional
E3: Found count | a scan of the chosen folder for `.specitout/sdd.json` | informational; the list itself is chosen next (DLG-SET-02)
E4: Create | name and folder | creates the workspace and, if a folder was chosen, opens Add projects
S1: state name taken: the name exists → Create is disabled and the field says so
I1: entry: New workspace in the Workspace manager; File > New Workspace (⌥⌘N); Return creates, Esc cancels
