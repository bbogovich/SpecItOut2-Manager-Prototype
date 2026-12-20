---
id: UC-INIT-08
title: Start a new prototype
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
persona: [PER-PROTO]
serves: [F-INIT-3]
realizes: [F-INIT-3.UC-1]
satisfies: [F-INIT-3.AC1, F-INIT-3.AC2, F-INIT-3.AC3, F-INIT-3.AC4]
screens: [DLG-INIT-03, SCR-VIBE-01]
source: [SRC-2#UC-INIT-01, SRC-4]
hash: ae941b705541
pins: [definition@0.2.0]
---

G1: Describe an idea in a paragraph, create a prototype from it and continue in VibeItOut.
P1: The prerequisites are ok; the VibeItOut plugin is available (UC-SET-01).
T1: The person chooses File > New Project > Prototype… (⌥⇧⌘N) in SpecItOut (DLG-INIT-03).
S1: The New prototype sheet opens with name, folder, kind, language, platform, template and the description field (DLG-INIT-03).
S2: The person types the name and chooses the folder; the sheet shows the repository, `<name>.docs` worktree and branches that will be made (DLG-INIT-03).
S3: The person chooses kind, language, platform and template; the template list is the same as in UC-INIT-02 (DLG-INIT-03).
S4: The person types the description paragraph; it will be stored word for word as the prototype's first source, SRC-1 (DLG-INIT-03).
S5: The person chooses the forge: Create a GitHub repository (owner, name, visibility shown) or Stay local (DLG-INIT-03).
S6: The plan line at the foot of the sheet lists the repository, the worktree and the branches; Show full dry run lists every file (DLG-INIT-03).
S7: The person confirms the plan in the sheet and clicks Create (DLG-INIT-03).
S8: The prototype is created; it is added to the workspace with the VibeItOut plugin enabled; the sheet offers Open in VibeItOut (DLG-INIT-03).
S9: The person clicks Open in VibeItOut; SpecItOut opens `vibeitout://open?project=<folder>`; the prototype window opens on the Prompt view (APP-7, SCR-VIBE-01).
X1: S1 — the description is empty → Create is disabled; the field says the description becomes the prototype's first source.
X2: S5 — no GitHub account → Create a GitHub repository offers Add account (UC-SET-05) and the sheet falls back to Stay local.
X3: S9 — VibeItOut is not installed → the prototype opens read-only in SpecItOut with the terminal command `vio run play` and an Install hint (APP-7).
X4: S7 — the folder already holds a git repository → the sheet offers Adopt this repository (`--existing`), which requires it to be clean.
X5: S7 — creation fails → the report lists what exists and Retry (DLG-CMN-04).
O1: The prototype repository, its `docs` worktree and `issues` branch exist; SRC-1 holds the description verbatim; the prototype is in the workspace; control is with VibeItOut.
K1: There is no gate; the person confirms the plan in the sheet (UXR-INIT-001).
W1: `vio init --name ShotList-Prototype --layout prototype --dir ~/Projects/ShotList-Prototype --impl-kind app --description '…'` (dry run) then `--apply`; `vio issues forge --create github --owner O --name N --private`.
