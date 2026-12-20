---
id: UXR-NAV-001
title: Inbox rows read in full
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
serves: [F-NAV-1]
applies_to: [SCR-SHELL-06]
source: [SRC-2#UC-NAV-02]
hash: 26268a35a074
pins: [definition@0.2.0]
---

C1: Each inbox row MUST carry the kind of decision, the item's ID chip and title, the project, the age and the owning app, and MUST be read by VoiceOver as one sentence.
C2: Rows MUST be grouped by project and ordered with the oldest waiting first.
V1: Read a row with VoiceOver: "Approve, feature F-12, CallSheet definition, waiting two days, SpecItOut".
