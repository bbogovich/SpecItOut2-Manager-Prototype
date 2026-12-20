---
id: F-SESS-5
title: Cost and transcript for each session
status: active
version: 0.2.0
rev: 0
page: FEAT.SESS
slot: features
order: 5
source: [SRC-9#cost-gap, SRC-2#UC-CST-01]
requires: [F-SESS-1]
hash: 39e104af4138
---

G1: A person can see what each session cost and read what it did, during and after the session.
C1: Each session shows the tokens used so far, and the price when pricing is configured.
C2: The session's transcript can be read after it ended, without altering it.
C3: Cost is recorded against the issue and the requirements the session served, by the project's own cost client.
C4: Session cost rolls up into the cost reports.
AC1: A running session shows its token count and, when pricing is configured, its cost, refreshed at least every minute (UC-1).
AC2: An ended session's transcript opens read-only (UC-1).
AC3: A session started for an issue appears under that issue in the cost report (UC-1).
AC4: The app never writes into transcript files (UC-1).
A1: F-CST-1
N1: Costs are recorded by the plugin's cost client; the app only reads them.
