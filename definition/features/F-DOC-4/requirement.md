---
id: F-DOC-4
title: Annotations follow edits; see what changed
status: active
version: 0.2.0
rev: 0
page: FEAT.DOC
slot: features
order: 4
source: [SRC-2#UC-NAV-07, SRC-10#drift, SRC-8#anchors]
requires: [F-DOC-2]
hash: ddcccde53c58
---

G1: Annotations stay true when the pages change, and a reader can see what changed since they last looked.
C1: When a page changes, each mark is checked against the new text: unchanged, moved, changed or gone.
C2: A mark whose text moved is re-anchored; one whose text changed or vanished is flagged stale, and the person decides to re-anchor or drop it.
C3: Pages and blocks changed since the person last read the site are marked.
C4: "Last looked" is remembered per person, per site.
AC1: After a page edit that moves a marked paragraph, the mark follows it and is not flagged (UC-1).
AC2: After an edit that changes or deletes a marked passage, the mark is flagged stale and shows its original quote (UC-1).
AC3: A person can re-anchor a stale mark to a new passage or drop it (UC-1).
AC4: Pages and blocks changed since the last look are marked on the page and in the page list (UC-2).
A1: F-DOC-2
N1: The old viewer stored a hash and text but never compared them.
