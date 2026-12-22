---
id: DLG-INIT-03
title: New prototype
status: active
version: 0.1.2
rev: 4
maturity: draft
area: INIT
kind: Sheet
serves: [F-INIT-3]
satisfies: [F-INIT-3.AC1, F-INIT-3.AC2, F-INIT-3.AC3, F-INIT-3.AC4]
uses: [PAT-8]
over: SCR-SHELL-01
source: [SRC-2#UC-INIT-01, SRC-4]
hash: 4d9c707b74d4
pins: [definition@0.2.0]
---

E1: Name | free text | becomes the repository and project name; unique in the folder
E2: Folder | a folder chosen with the system panel | the repository is made as a folder of this name; the `<name>.docs` worktree is made beside it
E3: Kind, language, platform, template | the same template matching as the Initialize wizard | the template list is limited to those that match the first three choices
E4: Description | a paragraph | required; stored word for word as the prototype's first source SRC-1 (`--description`)
E5: Forge | GitHub account and visibility | Create a GitHub repository (owner, name and visibility shown) or Stay local; without an account the first choice offers Add account
E6: Plan line | the dry run of `vio init` | the repository, worktree and branches; Show full dry run lists every file
E7: Create and open in VibeItOut | the answers | creates the prototype, adds it to the workspace and opens `vibeitout://open` (APP-7); when VibeItOut is not installed the prototype opens read-only here with the command that continues
S1: state empty description: no description → Create is disabled and the field says what it is for
S2: state existing repository: the folder holds a repository → the sheet offers Adopt this repository (`--existing`) if it is clean
I1: entry: File > New Project > Prototype… (⌥⇧⌘N) in SpecItOut; also New prototype in the Workspace manager
