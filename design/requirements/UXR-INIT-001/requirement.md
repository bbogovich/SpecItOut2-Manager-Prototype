---
id: UXR-INIT-001
title: Every initialization shows its dry run first
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
serves: [F-INIT-1]
applies_to: [SCR-INIT-01, DLG-INIT-03]
source: [SRC-2#UC-INIT-03]
hash: 0b8c935ae8d1
pins: [definition@0.2.0]
---

C1: Every initialization (product, implementation project, prototype) MUST run the client's dry run and show the plan before anything is written.
C2: The apply MUST run only after a person confirms the plan; an agent MUST NOT apply it on its own.
C3: The confirmation MUST be recorded with the person's alias and the time.
V1: Run each initialization with the folder watched; no file or branch appears before Confirm.
V2: The recorded confirmation names the alias and the plan it confirmed.
