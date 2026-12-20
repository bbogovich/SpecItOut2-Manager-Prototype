---
id: F-NAV-1
title: One inbox of decisions across the workspace
status: active
version: 0.2.0
rev: 0
page: FEAT.NAV
slot: features
order: 1
source: [SRC-2#UC-NAV-02, SRC-2#UC-NAV-08, SRC-2#UC-NAV-01, SRC-2#UC-NAV-10, SRC-2#UXD-23, SRC-9#needs-attention]
requires: [F-SUITE-2]
hash: 1966f60c0afa
---

G1: A person sees, in one place, every decision that waits on them in any project of the workspace, and decides each with its evidence in front of them.
C1: Decisions waiting on the acting role are gathered from every project: gates ready to decide, questions agents parked, agents waiting for input, failed runs and items made suspect.
C2: Each decision shows its evidence and what deciding it will change before it can be decided.
C3: A person chooses the role they act in; the choice limits what is listed and is recorded on each decision.
C4: When consecutive gates fall to the same person they can be decided in one sitting, each with its own record.
C5: After an unattended run, a digest lists what ran, which checks passed and what waits (later release).
C6: A decision that belongs to another app of the suite is listed like any other and opens in that app.
AC1: Every item whose gate belongs to the acting role appears once in the inbox, whatever project it is in (UC-1).
AC2: A decision cannot be taken until its evidence is shown, and what deciding it changes is stated first (UC-1).
AC3: A decision taken, withdrawn or made stale anywhere leaves the inbox of every app within five seconds (UC-1).
AC4: A decision that belongs to another app names that app and opens in it (UC-1).
AC5: When the next gate also falls to the same person, it can be decided without leaving the sitting, and each decision is recorded separately (UC-2).
AC6: Choosing a role lists only what waits on that role, opens the role's default place and is recorded on every decision taken (UC-3).
AC7: After an unattended run, a digest names what ran, which checks passed and what waits in the queues (UC-4).
A1: F-SUITE-2
N1: The plugins have no inbox command yet; the inbox is composed from the issue lists of each project (UXQ-1).
N2: AC7 belongs to a later release.
