---
id: UXR-GEN-002
title: No process state in the apps
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-1]
source: [SRC-2#UXR-GEN-002]
hash: c2fcaceea556
pins: [definition@0.2.0]
---

C1: The apps MUST keep only workspaces, layout, preferences and unfiled drafts; they MUST NOT keep a state machine of their own for items, issues or runs.
V1: Inspect the app's support folder: it contains no item state; two apps on one workspace agree after a refresh.
