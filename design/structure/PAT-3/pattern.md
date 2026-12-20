---
id: PAT-3
title: Change by editing, review by comparing
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#interaction-patterns, SRC-6#s7]
hash: 9b448286e057
pins: [definition@0.2.0]
---

R1: A change to an approved item starts by editing a draft of it (sio-docs draft); the draft's diff becomes the change request's body.
R2: Every proposed change is reviewed as a compare: side by side, overlaid, or as a diff; three-way when its base moved.
R3: The kind of change is chosen when it is filed: additive, revision (naming what it supersedes), correction, clarification or editorial.
R4: A draft belongs to one writer at a time; a draft another session holds is shown locked with its owner.
X1: Revise SCR-DEF-02 in MockItOut → a draft; Submit → a design issue whose body is the compare.
