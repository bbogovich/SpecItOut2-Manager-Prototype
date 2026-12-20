---
id: F-NAV-2
title: Open any ID, quick open and search
status: active
version: 0.2.0
rev: 0
page: FEAT.NAV
slot: features
order: 2
source: [SRC-2#UC-NAV-03, SRC-2#UC-NAV-04]
requires: [F-SUITE-2]
hash: c6010a05d91a
---

G1: A person gets from an ID, a name or a few words to the item in any project of the workspace in one step.
C1: An identifier, qualified by project where needed, opens the item it names.
C2: An identifier selected in any application's text can be looked up from outside the suite.
C3: Search covers features, requirements, issues, pages and notes of every project and says where each hit lives.
C4: An identifier that resolves to nothing says so and names where it looked.
AC1: An ID typed or chosen anywhere, in any project of the workspace, opens the item it names; a qualified ID resolves across projects (UC-1).
AC2: An ID selected in another application can be looked up in the suite from the system's own lookup (UC-1).
AC3: Search covers features, requirements, issues, pages and notes of every project in the workspace and names the project of each hit (UC-2).
AC4: An ID that resolves to nothing says so and lists the projects it searched (UC-1).
AC5: Results appear while the person types and each opens the item it names (UC-2).
A1: F-SUITE-2
