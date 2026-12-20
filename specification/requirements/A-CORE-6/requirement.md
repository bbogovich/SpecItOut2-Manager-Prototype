---
id: A-CORE-6
title: Documentation viewer engine
status: active
version: 0.2.0
rev: 0
page: ARCH
slot: elements
order: 6
requires: [A-CORE-2]
realizes: [F-SUITE-5]
source: [SRC-10#overlay]
hash: 129f3c244de5
---

C1: The viewer engine SHALL build a tier's site from an overlay configuration and output folder in the app's cache, and SHALL NOT write into the repository.
C2: The viewer engine SHALL stamp each rendered block with its source file and line.
C3: The viewer engine SHALL anchor an annotation by page, source file and line, heading path and quoted text with context, and SHALL find it again after the page changes by its quoted text.
C4: The viewer engine SHALL work with the site generator the project uses (Zensical or MkDocs).
V1: After viewing and annotating a project, git status in its worktrees is clean.
