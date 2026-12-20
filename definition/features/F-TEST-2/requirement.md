---
id: F-TEST-2
title: File a bug that inherits the trace
status: active
version: 0.2.0
rev: 0
page: FEAT.TEST
slot: features
order: 8
source: [SRC-2#UC-TEST-03, SRC-2#UC-TEST-06]
requires: [F-SUITE-1]
hash: f6578c2aa2ac
---

G1: A tester files a bug that already carries what a developer needs to diagnose it.
C1: A bug filed from a failed item inherits the item, the work item, the requirement and the test case.
C2: A bug found outside any item is filed with the observation and evidence; its feature is assigned at diagnosis.
C3: A new bug lands at triage.
AC1: A bug filed from an item cites the item, work item, requirement and test case without the tester typing them (UC-1).
AC2: A bug filed without an item is accepted with a title, an observation and evidence, and is assigned a feature at diagnosis (UC-2).
AC3: A new bug is at triage and appears in the developer's queue of bugs (UC-1).
A1: F-COR-1
