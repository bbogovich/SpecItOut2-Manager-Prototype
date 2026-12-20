---
id: F-NAV-5
title: File an issue in any project
status: active
version: 0.2.0
rev: 0
page: FEAT.NAV
slot: features
order: 5
source: [SRC-2#UC-NAV-09, SRC-2#UXD-6]
requires: [F-SUITE-2]
hash: ba27ecbaada2
---

G1: A person who notices a need, a defect or an unclear passage files it in the right project from wherever they are.
C1: An issue of any type can be filed in any project of the workspace without changing context.
C2: Filing runs intake: a need goes to Define, a defect to Implement, an unclear passage to the repository that owns it.
C3: A selection of text, or an annotation on a page, can start the issue.
C4: A draft is kept until it is filed.
C5: A filed issue can be withdrawn shortly after.
AC1: An issue of any type can be filed in any project of the workspace from any place, the project defaulting from the context (UC-1).
AC2: Intake proposes where the issue belongs and the person can confirm or change it before filing (UC-1).
AC3: A selection or annotation fills the issue's quotation and its source reference (UC-1).
AC4: An unfiled draft survives quitting the app (UC-1).
AC5: A filed issue shows its ID and can be withdrawn within ten minutes (UC-1).
