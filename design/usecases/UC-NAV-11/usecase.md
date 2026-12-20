---
id: UC-NAV-11
title: Move to another app of the suite on an item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [all]
serves: [F-SHELL-3]
realizes: [F-SHELL-3.UC-1]
satisfies: [F-SHELL-3.AC1, F-SHELL-3.AC2, F-SHELL-3.AC3]
screens: [SCR-SHELL-06, SCR-SHELL-01]
source: [SRC-11#UXD-4]
hash: 77691be999ba
pins: [definition@0.2.0]
---

G1: Continue work on an item in the app of the suite that owns that work, landing on the item with the same context.
P1: An item is in front of the person in one app; another app owns the work on it (a ready implementation issue belongs to BuildItOut, a design to MockItOut).
T1: The person chooses "Open in <App>" on a row, a chip's context menu, or Item ▸ Open in… (⌥⌘O).
S1: The app builds a deep link with the workspace, project, ID and acting role (APP-7) and hands it to the system (PAT-8).
S2: The owning app opens, or comes to the front, on the item; its window shows the same workspace and the same inbox (APP-6).
S3: The previous app stays open at the place the person left; ⌘[ in the new app, or choosing the previous app in the Dock, returns there.
X1: S1 — the owning app is not installed → the item opens in this app, read-only, with the terminal command that does the work and a link to install the app.
X2: S2 — the app is open on another workspace → it opens a new window on this workspace.
X3: S1 — the item no longer exists or moved to another project → the target app says so and offers the project where the ID resolves (UC-NAV-03).
O1: Nothing is recorded; the person's place in both apps is remembered.
W1: Open the project in a terminal and run the stage's skill from the plugin; deep links are `specitout://`, `builditout://`, `vibeitout://`, `mockitout://`, `architout://` with `open?project=…&id=…`.
