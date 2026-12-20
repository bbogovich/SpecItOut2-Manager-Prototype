---
id: UXR-TEST-001
title: A failed item is not passed without new evidence
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TEST
serves: [F-TEST-1]
applies_to: [SCR-TEST-02]
source: [SRC-2#UC-TEST-02]
hash: d5e6ed8cc501
pins: [definition@0.2.0]
---

C1: The app MUST NOT record Pass on an item whose last result is fail unless evidence was added after that result.
C2: When Pass is disabled for this reason the control MUST say so in its hover text and to assistive technology.
C3: Evidence of earlier runs MUST remain visible and MUST NOT count as new evidence.
V1: Fail an item, reopen it, and try to pass it without evidence; Pass is disabled with the reason.
V2: Attach a file and Pass becomes enabled.
