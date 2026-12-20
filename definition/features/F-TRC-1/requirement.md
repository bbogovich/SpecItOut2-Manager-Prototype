---
id: F-TRC-1
title: Trace forward and backward
status: active
version: 0.2.0
rev: 0
page: FEAT.TRC
slot: features
order: 1
source: [SRC-2#UC-TRC-01, SRC-2#UC-TRC-02, SRC-2#UC-TRC-05]
hash: a8259030c5cf
---

G1: A person follows an item from what was asked for to what shipped, and from code back to why it exists.
C1: From a feature, the trace lists designs, requirements, issues, commits, documentation, tests, bugs and release, with each link's version.
C2: From a file, symbol or ID, the trace leads back to the requirement, design and feature it serves.
C3: Every item in a trace opens in place.
C4: Across projects, a qualified ID leads into the other project at its pinned version.
AC1: Starting from a feature, every requirement, design, issue, commit, test and release that cites it appears in the trace (UC-1).
AC2: Starting from a source file, the requirement the code's commit trailers cite is reached in at most three steps (UC-2).
AC3: A cited item that does not exist is shown as a broken link, not omitted (UC-1).
A1: F-SUITE-1
N1: The plugins have no `sio trace` command yet; traces are composed from citations, issues, commit trailers and ledgers (UXQ-1).
