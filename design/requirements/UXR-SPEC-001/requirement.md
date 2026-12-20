---
id: UXR-SPEC-001
title: Annotations on a specification file clarifications
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
serves: [F-SPEC-3]
applies_to: [SCR-SPEC-01]
source: [SRC-2#UC-SPEC-03, SRC-2#UXD-6]
hash: 381765b8f820
pins: [definition@0.2.0]
---

C1: An annotation on a specification file as a clarification issue that carries the page, heading path, quoted text and specification version MUST join the batch of the work item its requirement serves.
C2: An unfiled annotation MUST persist locally across restarts and MUST NOT be sent anywhere until the person files it.
C3: After a rebuild an annotation whose quote no longer matches MUST be marked as moved and MUST NOT be silently re-anchored.
V1: File an annotation and find its clarification, with the quote, in the work item's batch.
V2: Quit with an unfiled annotation and reopen; it is still there and no issue exists.
V3: Edit the quoted sentence, rebuild, and see the annotation marked as moved.
