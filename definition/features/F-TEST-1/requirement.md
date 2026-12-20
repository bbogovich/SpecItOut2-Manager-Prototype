---
id: F-TEST-1
title: Run verification items with evidence
status: active
version: 0.2.0
rev: 0
page: FEAT.TEST
slot: features
order: 7
source: [SRC-2#UC-TEST-01, SRC-2#UC-TEST-02, SRC-2#UC-TEST-07]
requires: [F-SUITE-1]
hash: a354c8ae2b55
---

G1: A tester follows a verification item's steps against the build and records the result with evidence.
C1: A verification item shows its steps, its expected result and the requirement or test case it checks.
C2: The tester records what was observed and attaches evidence, then passes, fails or skips the item.
C3: A failed item is not passed again without new evidence.
C4: A verification item can be waived by the QA lead with a reason, which is listed in the readiness report.
AC1: Every recorded result carries the observed text and at least one piece of evidence unless the item is waived (UC-1).
AC2: An item that failed can be passed only when a newer result adds evidence (UC-1).
AC3: A waiver without a reason is refused and every waiver is listed in the readiness report (UC-2).
A1: F-SUITE-1
N1: Acceptance items belong to the product owner and are run in SpecItOut (UC-DEL-08 and UC-DEL-09 of the Deliver area).
