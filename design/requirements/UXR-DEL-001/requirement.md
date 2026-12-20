---
id: UXR-DEL-001
title: A release record is permanent
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
serves: [F-DEL-2]
applies_to: [SCR-DEF-07]
source: [SRC-2#UC-DEL-03, SRC-2#UXD-34]
hash: 0a28d2a5f3fa
pins: [definition@0.2.0]
---

C1: A recorded release MUST be shown read-only with no control that edits or deletes it.
C2: A mistake in a recorded release MUST be corrected in the next release's notes, and the interface MUST say so where the record is shown.
C3: A go MUST write the record and the tag together; if either cannot be written, neither MUST be.
C4: A no-go MUST leave the release history unchanged.
V1: Open a recorded release: no edit or delete control exists, and the notice about the next release is shown.
V2: Force the tag to fail (an existing tag): no record is written and the sheet shows why.
V3: Choose No-go: the release history has the same entries as before.
