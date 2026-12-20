---
id: F-SPEC-1
title: Pick up pushed requirements as batches
status: active
version: 0.2.0
rev: 0
page: FEAT.SPEC
slot: features
order: 1
source: [SRC-2#UC-SPEC-01, SRC-2#UC-SPEC-09, SRC-2#UC-SPEC-10, SRC-2#UXD-19]
requires: [F-DEF-2]
hash: 56f89c2285fa
---

G1: A specification maintainer sees the requirements pushed from an approved definition arrive as a batch, with their source and version, and can start work on them.
C1: Applying a definition change set pushes one issue per definition requirement into each target specification, stamped with the definition version it came from.
C2: The arrivals of a work item are grouped as one batch, with the feature or change request they serve.
C3: A batch for a feature flagged for architect review is held until the architect approves its requirements.
C4: Other incoming issues of the specification are listed beside the batches: clarifications, corrections, proposed test cases and page-split proposals.
AC1: Every issue pushed by a definition apply appears in exactly one batch with its definition version (UC-1).
AC2: A batch held for architect review says so and cannot be taken into drafting (UC-1).
AC3: An incoming issue of any type is listed with its type, source and age (UC-1).
A1: F-SPEC-2
N1: The architect-review flag and parent and sub-issue links are in the proposal only; the plugins push one specification issue per requirement and a batch is composed from the source version (UXQ-1).
