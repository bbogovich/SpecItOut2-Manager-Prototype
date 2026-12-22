---
id: DLG-SET-02
title: Add projects
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-2]
satisfies: [F-SET-2.AC2, F-SET-2.AC3, F-SET-2.AC4]
over: SCR-SET-02
source: [SRC-2#DLG-SET-02]
hash: 28cb1417998e
pins: [definition@0.2.0]
refs: [DLG-SET-03]
---

E1: Folder | the folder to scan, four levels deep | Choose another folder… and Rescan; dropping a folder onto the sheet scans it
E2: Scan result | every repository with `.specitout/sdd.json` | a table: tick box, name, kind, plugin state, pin; unreadable manifests are listed with the reason and cannot be ticked; repositories already in the workspace are ticked and disabled
E3: Fix… | the selected rows that carry a plugin flag | opens Enable plugin for project (DLG-SET-03)
E4: Add | the ticked rows | adds them to the workspace and closes the sheet
S1: state empty: nothing found → 'No SpecItOut projects below this folder' with Choose another folder… and Initialize…
S2: state scanning: the scan runs → rows appear as found
I1: entry: Add projects in the Workspace manager, after New workspace, or a folder dropped on the sidebar
A1: A row is read as 'RunOfShow-Prototype, prototype, wrong plugin'
