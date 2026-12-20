---
id: F-VIBE-1
title: Start a prototype from a description
status: active
version: 0.2.0
rev: 0
page: FEAT.VIBE
slot: features
order: 1
source: [SRC-4#14, SRC-4#vibe-init]
hash: e8c40a7fa3e1
---

G1: A person turns a name and a short description into a working prototype project, ready to receive prompts, without setting up repositories by hand.
C1: A new prototype is created with its code, its documents and its issues kept apart, from a name, a folder, a short description and the kind of thing being built.
C2: The plan of what will be created is shown before anything is written; nothing is created until the person confirms.
C3: An existing clean repository can be adopted as the code of a new prototype.
C4: A folder that already holds a SpecItOut or VibeItOut project is refused with the reason.
AC1: Starting a prototype shows the repositories, branches and files that will be created, and creates nothing until the person confirms (UC-1).
AC2: After confirming, the prototype is part of the workspace with an empty queue and a stopped run (UC-1).
AC3: A clean existing repository is adopted without moving its history (UC-1).
AC4: A folder that already holds a project of either kind is refused, and the refusal names the project found (UC-1).
A1: F-SUITE-1
N1: Built by `vio init --layout prototype`; a dry run unless `--apply`.
