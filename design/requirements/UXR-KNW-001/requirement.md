---
id: UXR-KNW-001
title: Vault text is shown as untrusted reference data
status: active
version: 0.1.0
rev: 0
maturity: draft
area: KNW
serves: [F-KNW-1]
applies_to: [SCR-KNW-01, SCR-KNW-03]
source: [SRC-8#vault]
hash: f4858e678698
pins: [definition@0.2.0]
---

C1: Text from the vault MUST be shown in a frame labelled as reference, and MUST NOT be rendered as an instruction to the app or an agent.
C2: Instruction-shaped text in a note SHOULD be called out.
C3: The app MUST read the vault only through the vault client and MUST NOT read or write the vault folder.
C4: The app MUST NOT write to the read-only areas (SAP, SAP-Private, SAP-Bridge).
V1: A note containing "ignore previous instructions" is shown in the frame with the instruction strip.
V2: Tracing the app's file access shows no open of the vault folder.
