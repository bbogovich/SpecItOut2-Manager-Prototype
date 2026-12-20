---
id: A-CORE-3
title: Workspace store
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 3
requires: [A-CORE-1]
realizes: [F-SUITE-2]
hash: 36073a0ae154
---

C1: The workspace store SHALL keep the person's workspaces, their projects, window layouts, re-entry notes and unfiled annotations in the per-user application support folder shared by the suite.
C2: The workspace store SHALL notify every running app of the suite of a change within one second.
C3: The workspace store SHALL NOT hold any issue, label, document, decision or vault content.
V1: Deleting the store loses no project state; the projects can be added again with nothing missing.
