---
id: PAT-5
title: Command failure and recovery
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#UXR-GEN-012, SRC-8#errors]
hash: 6b435d83cd30
pins: [definition@0.2.0]
---

R1: A failed plugin command is shown where it was needed: an inline banner naming the command in the client's own words, with Retry and Show log.
R2: A failure that comes from setup (a client missing, a plugin not enabled, a token missing) offers Fix setup, which opens the setup checklist on that line (SCR-SET-01).
R3: A write refused because another session holds the item (a queue lock or a draft) says who holds it and offers to wait or open that session.
R4: Output that is not the expected JSON is treated as a failure and shown raw in the log, never guessed at.
R5: Nothing is retried silently more than once; a second failure stays on screen until the person acts.
X1: "vio issues label 41 --set ready failed: issue #41 is held by run 20261219-…; held by the implementer session in BuildItOut" · Wait · Open session.
