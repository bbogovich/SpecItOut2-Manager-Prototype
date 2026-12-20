---
id: F-ARC-1
title: Give the verdict and allocation
status: active
version: 0.2.0
rev: 0
page: FEAT.ARC
slot: features
order: 1
source: [SRC-2#UC-ARC-01, SRC-2#UC-ARC-04]
requires: [F-SUITE-1]
hash: c96d08a3e0e3
---

G1: An architect sees every item waiting on them, and judges a design feasible, with the components that own it, so the Product Owner can approve it.
C1: One queue lists designs awaiting a verdict, features open for an optional evaluation, features awaiting architect review and items to declare spec-ready.
C2: A verdict drafted by an agent is edited and confirmed by the architect; it states feasible, feasible with conditions or not feasible, with the reason.
C3: The allocation names the components and specifications that own the design.
C4: A feasible verdict marks the design ready for the Product Owner's approval.
AC1: Every design waiting for a verdict appears in the queue with its age (UC-1).
AC2: A verdict records the architect's identity, the judgement and the reason (UC-2).
AC3: A design with a feasible verdict becomes ready for the Product Owner's gate (UC-2).
AC4: A verdict of not feasible returns the design to the designer with the reason (UC-2).
N1: Verdict is a design-tier issue at `ready` after the `verdict-drafter` agent; no `sio verdict` command exists yet (UXQ-1).
