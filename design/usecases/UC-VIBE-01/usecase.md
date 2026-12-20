---
id: UC-VIBE-01
title: Start a prototype
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
serves: [F-VIBE-1]
realizes: [F-VIBE-1.UC-1]
satisfies: [F-VIBE-1.AC1, F-VIBE-1.AC2, F-VIBE-1.AC3, F-VIBE-1.AC4]
screens: [DLG-INIT-03, SCR-VIBE-02]
source: [SRC-4#14, SRC-4#vibe-init]
hash: f230e2b6098e
pins: [definition@0.2.0]
---

G1: Turn a name and a short description into an empty prototype that is ready for its first prompt, after seeing exactly what will be created.
P1: A workspace is open; the target folder is empty, or holds a clean Git repository to adopt, or does not exist yet.
T1: The person chooses New prototype… in VibeItOut's File menu, or in the sidebar of any app (⌥⇧⌘N).
S1: The sheet asks for the prototype's name, its folder, a one-paragraph description and what is being built: app, library, command-line tool, service or other (DLG-INIT-03).
S2: The sheet offers "Adopt the existing repository" when the folder holds a clean repository, and "Design tier: yes or no" for prototypes with no screens.
S3: The person clicks Show plan; the sheet lists the repositories, branches and files that would be created: code on main, an orphan docs branch checked out beside the code folder, an orphan issues branch, the project manifest, CLAUDE.md and the plugin settings (DLG-INIT-03).
S4: The person clicks Create; the app runs the command and shows its output as it runs (PAT-5).
S5: The prototype joins the workspace and opens on the Prompt view with the description placed in the first prompt, not yet sent (SCR-VIBE-02).
X1: S1 — the folder already holds a SpecItOut or VibeItOut project → refused naming the project and its kind; nothing is written.
X2: S2 — the folder holds a repository with uncommitted changes → Adopt is disabled with "Commit or stash first".
X3: S4 — the command fails → the output stays visible with Retry; a partly created folder is named so the person can remove it.
X4: S1 — the vibeitout plugin is not installed or enabled for the folder's parent → the sheet says so and gives the settings change (APP-6).
O1: A prototype project exists with `kind: prototype` in its manifest, an empty queue and a stopped run; the app records it in the workspace.
K1: No gate; the dry-run plan and the Create button are the person's confirmation.
W1: `vio init --name ShotList-Prototype --layout prototype --dir ~/Projects/ShotList-Prototype --impl-kind app --description "…"` shows the plan; add `--apply` to create it; `--existing` adopts a clean repository; `--design no` omits the design tier.
