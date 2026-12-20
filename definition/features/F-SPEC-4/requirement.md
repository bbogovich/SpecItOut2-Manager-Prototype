---
id: F-SPEC-4
title: Approve and apply change sets with versions, history and suspects
status: active
version: 0.2.0
rev: 0
page: FEAT.SPEC
slot: features
order: 4
source: [SRC-2#UC-SPEC-04, SRC-2#UC-SPEC-06, SRC-2#UC-SPEC-07, SRC-2#UC-SPEC-08, SRC-2#UC-SPEC-11, SRC-2#UXD-33]
requires: [F-SPEC-2]
hash: ccc03e48599c
---

G1: The architect approves a set of requirement drafts as one decision, the specification version moves, and anyone can read a requirement's history and what cites it.
C1: The architect sees every draft of the change set against its base and decides all of them in one decision, which records the person and role.
C2: After approval the drafts are applied: change records are written, the specification version is raised and the site is rebuilt.
C3: A requirement shows its versions, its change records and the items that cite it.
C4: Items that cite a replaced or retired requirement become suspect and are listed for the people who own them.
C5: The architect declares a specification ready for implementation after approval (the declaration is in the architect's own application).
C6: Cross-specification conflicts and audit findings are found and filed as corrections (V2).
C7: The maintainer can build and preview a tree and read the checker's findings before committing (V2).
AC1: The decision covers every ready draft of the change set and no draft that is not ready (UC-1).
AC2: After approval the specification version is higher and a change record exists for each item changed (UC-1).
AC3: An approval cannot be given by an agent (UC-1).
AC4: A requirement's history lists each version with its change record and issue (UC-2).
AC5: Every citing item of a replaced requirement is shown as suspect (UC-2).
A1: F-DEL-2
N1: The plugins apply with sio change apply, which releases, builds, merges and tags the working branch and closes the issue.
