---
id: UC-SET-02
title: Create a workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [PER-ADM]
serves: [F-SET-2]
realizes: [F-SET-2.UC-1]
satisfies: [F-SET-2.AC1]
screens: [SCR-SET-02, DLG-SET-01]
source: [SRC-2#UC-SET-02]
hash: ef6bdef44c91
pins: [definition@0.2.0]
---

G1: Group the projects one person works on into a named workspace on this machine.
P1: The prerequisites are ok (UC-SET-01).
T1: The person clicks New workspace in the Workspace manager (SCR-SET-02), or File > New Workspace (⌥⌘N).
S1: The New workspace sheet opens with a name field and a Choose folder button for the folder that holds the projects (DLG-SET-01).
S2: The person types a name and optionally chooses a folder; the sheet shows how many projects it finds below that folder (DLG-SET-01).
S3: The person clicks Create; the workspace is added to the list and opened (SCR-SET-02).
S4: If a folder was chosen, the Add projects sheet opens with the scan result (UC-SET-03, DLG-SET-02).
X1: S2 — the name is already used → the Create button stays disabled and the field says why.
X2: S2 — no folder is chosen → the workspace is created empty and the manager offers Add projects.
X3: S3 — the workspace list cannot be written → the sheet stays open with the error and Retry (DLG-CMN-04).
O1: A workspace exists in the suite's shared store; every app of the suite lists it; no repository is touched.
W1: There is none; workspaces are kept by the apps (the shared core) in `~/.claude/specitout-workspaces.json`.
