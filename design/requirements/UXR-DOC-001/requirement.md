---
id: UXR-DOC-001
title: Viewing or annotating never writes into the repository
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
serves: [F-DOC-1, F-DOC-2]
applies_to: [SCR-DOC-01]
source: [SRC-10#overlay, SRC-9#spec-editor]
hash: 6e11fe92a288
pins: [definition@0.2.0]
---

C1: Building a site for reading MUST write only into the app's own folder, using an overlay configuration that inherits the project's.
C2: Viewing or annotating MUST NOT create, change or delete any file, branch or tag in the project repository.
C3: The overlay MUST stamp each block with its source line and the page's source path, and MUST NOT replace the project's own extensions or hooks.
C4: An unfiled annotation MUST be stored outside the repository.
V1: `git status --porcelain` and `git branch` of the project are unchanged after a reading and annotating session.
V2: The rendered HTML of a page with and without the overlay is identical except for the stamps.
