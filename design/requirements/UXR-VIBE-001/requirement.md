---
id: UXR-VIBE-001
title: The chat session never writes code
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
serves: [F-VIBE-2]
applies_to: [SCR-VIBE-02, SCR-VIBE-03]
source: [SRC-4#vibe-change]
hash: d2c9c8909851
pins: [definition@0.2.0]
---

C1: The Prompt view MUST NOT offer any action that edits source code; every code change MUST be a queued issue run by a fresh agent.
C2: Code views MUST show code read-only; the only action on a line is Prompt about this.
V1: Inspect the Prompt, Site and Health views and the code view: no control writes a file outside the documents and the queue.
