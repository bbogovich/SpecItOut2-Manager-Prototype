---
id: JR-SM
title: "Spec Maintainer: requirements arrive, a change set leaves"
status: active
version: 0.1.0
rev: 0
maturity: draft
persona: [PER-SM]
serves: [F-SUITE-1]
source: [SRC-2#personas]
hash: 7edc603bd52d
pins: [definition@0.2.0]
---

J1: SpecItOut opens on Specify; a batch of pushed requirements waits in the incoming list (UC-SPEC-01).
J2: A spec-author agent drafts the requirements; the maintainer refines them in the document with annotations (UC-SPEC-02, UC-DOC-02).
J3: An unclear passage becomes a clarification on the work item (UC-DOC-03).
J4: The change set is marked ready and the architect approves it (UC-SPEC-04).
J5: The change is applied with a new specification version; suspects downstream are listed (UC-SPEC-04, UC-TRC-04).
B1: Every requirement in the change set is reviewed as a diff against its base.
