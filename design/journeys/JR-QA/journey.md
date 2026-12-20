---
id: JR-QA
title: "QA tester: verification items with evidence"
status: active
version: 0.1.0
rev: 0
maturity: draft
persona: [PER-QA]
serves: [F-SUITE-1]
source: [SRC-2#personas]
hash: 2eeafee5f836
pins: [definition@0.2.0]
---

J1: BuildItOut opens on Verify, listing the verification items ready to run (UC-TEST-01).
J2: The tester runs an item step by step, attaching evidence, and passes or fails it (UC-TEST-02).
J3: A failure becomes a bug that inherits the item's trace (UC-TEST-03).
H1: To the developer — the bug is triaged and diagnosed in BuildItOut.
B1: Filing a bug from a failed item takes one sheet with the trace pre-filled.
