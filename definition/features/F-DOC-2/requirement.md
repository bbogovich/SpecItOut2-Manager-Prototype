---
id: F-DOC-2
title: Annotate a passage
status: active
version: 0.2.0
rev: 0
page: FEAT.DOC
slot: features
order: 2
source: [SRC-2#UXD-6, SRC-10#annotations, SRC-8#annotations]
requires: [F-DOC-1]
hash: 9fc6fa980659
---

G1: A person marks a passage of a documentation page to comment on, in the page itself, precisely enough to find it again.
C1: A passage is marked by choosing a block (paragraph, heading, list item, table, diagram) or by selecting text inside one.
C2: A mark keeps the quoted text, a little text before and after it, the page, the source file and line, and the version of the site it was made on.
C3: A mark is private to the person until they file it.
C4: Marks are shown on the page, and listed beside it, and can be removed.
AC1: A person can mark a whole block and a selected phrase inside a block; both are shown on the page (UC-1).
AC2: A mark records quote, prefix, suffix, source file, source line and site version (UC-1).
AC3: An unfiled mark is stored outside the repository and is gone from the shared project if the person does nothing (UC-1).
A1: F-DOC-1
N1: The previous MkDocs viewer anchored only blocks and never re-checked them; this feature adds text selection.
