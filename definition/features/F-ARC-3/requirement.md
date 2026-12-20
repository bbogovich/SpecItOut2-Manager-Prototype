---
id: F-ARC-3
title: Architecture items and the upstream watch
status: active
version: 0.2.0
rev: 0
page: FEAT.ARC
slot: features
order: 3
source: [SRC-2#UC-ARC-09, SRC-2#UC-ARC-10, SRC-2#UC-ARC-11]
requires: [F-ARC-1]
hash: d331392d3270
---

G1: An architect edits architecture items, watches what changes upstream, and declares work ready for specification when it is applied everywhere it is needed.
C1: Architecture items (components, data models, decisions) are edited as drafts and recorded with a summary.
C2: The architect sees what changed upstream in features, change requests and designs, and in the specifications, since the last look, and what it made suspect.
C3: Spec-ready is declared per target specification once the pushed requirements are applied in each.
AC1: Editing an architecture item produces a draft; the stored item changes only on recording (UC-1).
AC2: The watch lists changes since the last look with the items they made suspect (UC-2).
AC3: Spec-ready can be declared for a work item only when its requirements are applied in every named target (UC-3).
N1: `sio-docs draft|record`; changes by `sio-docs changes`; the upstream pointer is kept by the app.
