---
id: UC-SET-04
title: Switch workspace or project context
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
persona: [all]
serves: [F-SET-2]
realizes: [F-SET-2.UC-4]
satisfies: [F-SET-2.AC7]
screens: [SCR-SHELL-01, SCR-SHELL-02, DLG-SHELL-03]
source: [SRC-2#UC-SET-04]
hash: 51712d94c8dc
pins: [definition@0.2.0]
---

G1: Move between workspaces and projects without losing the place held in each.
P1: Two or more workspaces exist, or a workspace has two or more projects.
T1: The person chooses a workspace or a project in the toolbar's context control, or in the sidebar, or presses ⌘K and types its name (SCR-SHELL-01).
S1: The context menu lists workspaces, then the projects of the current one with their kind and the number of waiting decisions (DLG-SHELL-03).
S2: The person chooses a workspace; the window shows that workspace's sidebar, inbox and agents (SCR-SHELL-02).
S3: The window restores the view, the selected item and the scroll position last used in that workspace (SCR-SHELL-01).
S4: The person chooses a project; the content shows that project's view that was last open.
X1: S2 — the last project of that workspace was removed or moved → the window opens on the inbox with a note.
X2: S2 — agent sessions are running in the workspace left → they keep running and show in the sidebar's Agents section of the other workspace only as a count (UXD-3).
O1: Each workspace and project keeps its place; the last workspace is reopened at the next launch.
W1: There is none; context is kept by the apps.
