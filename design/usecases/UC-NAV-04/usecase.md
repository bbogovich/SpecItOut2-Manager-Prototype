---
id: UC-NAV-04
title: Search the workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [all]
serves: [F-NAV-2]
realizes: [F-NAV-2.UC-2]
satisfies: [F-NAV-2.AC3, F-NAV-2.AC5]
screens: [DLG-SHELL-01]
source: [SRC-2#UC-NAV-04]
hash: 5e7a90cce908
pins: [definition@0.2.0]
---

G1: Find a feature, requirement, issue, page or note by a few words, across every project.
P1: A workspace with projects is open.
T1: The person opens quick open (⌘K) and types text, or presses ⌘F in a list.
S1: Results appear while the person types, in groups: Items, Issues, Pages, Notes; each shows its ID chip, title, a snippet and the project (DLG-SHELL-01).
S2: The person narrows with a scope token typed in the field (`in:CallSheet-Spec`, `type:issue`) or the scope control.
S3: The person selects a result with the arrow keys; the inspector shows a preview; Return opens the item.
S4: ⌥Return opens the result in a new window (UC-SHELL-01).
X1: S1 — nothing matches → "No result for 'term'" with the scopes searched and an offer to widen the scope.
X2: S1 — the vault is not reachable → results omit notes and a line names the failed command (DLG-CMN-04).
O1: The chosen item is open; nothing is recorded except the recent searches kept locally.
W1: `sio-docs locate <text>`, `sio issues list`, `sio-vault search <text>` per project; the plugins have no one search command (UXQ-1).
