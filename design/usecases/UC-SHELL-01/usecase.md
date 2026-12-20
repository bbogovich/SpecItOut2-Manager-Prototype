---
id: UC-SHELL-01
title: Open a second window on another context
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
persona: [all]
serves: [F-SHELL-2]
realizes: [F-SHELL-2.UC-1]
satisfies: [F-SHELL-2.AC1, F-SHELL-2.AC2, F-SHELL-2.AC3]
screens: [SCR-SHELL-01, DLG-SHELL-03]
source: [SRC-2#UXD-24]
hash: 7b8a98ed2b47
pins: [definition@0.2.0]
---

G1: Keep two pieces of work open side by side, each with its own context and role.
P1: A workspace is open in one window.
T1: The person chooses File ▸ New Window (⌃⌘N), or "Open in New Window" on a project, an item or a search result.
S1: A new window opens on the same workspace at the Inbox, or on the chosen item (SCR-SHELL-01).
S2: The person changes the context with the workspace and project menu (DLG-SHELL-03), the view or the acting role; the first window does not change.
S3: The person decides something in one window; the other window's inbox updates.
X1: S1 — the person chooses a different workspace → the window opens on it; the two workspaces stay independent.
O1: Each window's context, view and role are remembered and restored at the next launch.
W1: Open a second terminal in another project folder.
