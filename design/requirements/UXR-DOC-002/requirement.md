---
id: UXR-DOC-002
title: An annotation keeps its anchor quote and flags itself stale
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
serves: [F-DOC-2, F-DOC-4]
applies_to: [SCR-DOC-01, DLG-DOC-01]
source: [SRC-10#drift, SRC-8#anchors]
hash: 66c3c47c6d2b
pins: [definition@0.2.0]
---

C1: An annotation MUST keep its anchor quote, prefix, suffix, source path, source line, block hash and the site version.
C2: When a page changes, every annotation MUST be compared with it: same place, moved, changed, or gone.
C3: An annotation whose text no longer matches MUST be flagged stale and show its original quote; it MUST NOT silently point at another passage.
C4: A filed issue MUST carry the anchor, and MUST NOT be edited when the passage changes.
V1: Edit a marked paragraph; the annotation shows "text changed" with its original quote.
V2: Move a marked paragraph to another place; the annotation follows and is not flagged.
