---
id: UC-SET-03
title: Add existing projects to a workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-2]
realizes: [F-SET-2.UC-1]
satisfies: [F-SET-2.AC2, F-SET-2.AC3, F-SET-2.AC4]
screens: [DLG-SET-02, DLG-SET-03]
source: [SRC-2#UC-SET-03]
hash: e273631817b1
pins: [definition@0.2.0]
---

G1: Find the repositories under a folder that carry `.specitout/sdd.json` and add them to the workspace with their kinds and pins.
P1: A workspace is open.
T1: The person clicks Add projects in the Workspace manager (SCR-SET-02), or drags a folder onto the sidebar.
S1: The Add projects sheet asks for a folder and scans it to a depth of four levels; each repository with `.specitout/sdd.json` becomes a row (DLG-SET-02).
S2: Each row shows the project name, its kind (a prototype, or definition, design, specification, implementation), its tiers and pin, and its plugin state: ok, missing, both or user-level (DLG-SET-02).
S3: The person ticks the rows to add; rows already in the workspace are shown ticked and disabled (DLG-SET-02).
S4: For a row with a plugin flag, the person clicks Fix; Enable plugin for project opens (DLG-SET-03, UC-SET-09).
S5: The person clicks Add; the projects appear in the sidebar under Products or Prototypes (SCR-SHELL-02).
X1: S1 — nothing is found → the sheet says so and offers Choose another folder and Initialize a project (UC-INIT-01).
X2: S2 — `sdd.json` cannot be read or has no `kind` → the row is shown with the reason, cannot be ticked and offers Show file.
X3: S2 — the project lists more than one kind that mixes `prototype` with another → the row is flagged: a project has one workflow (UC-SET-09).
X4: S5 — a project is added that needs a plugin the person did not fix → it is added with its flag shown in the sidebar; its agent sessions do not start until it is fixed.
O1: The workspace lists each chosen project with its kind; nothing in any repository changed.
K1: There is no gate; adding is a local, reversible choice (UC-SET-10).
W1: `find <folder> -name sdd.json -path '*/.specitout/*'`, then `sio env --project <dir>` for the kind, tiers and pin of each.
