---
id: PAT-6
title: Annotation to issue or prompt
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-10#annotations, SRC-9#spec-editor, SRC-8#docs-mode]
hash: db7123d912b3
pins: [definition@0.2.0]
---

R1: In a documentation site, a person selects text or picks a block; the annotation keeps the page, the source file and line, the heading path and the quoted text with a little context on each side.
R2: Annotations stay drafts on this machine until filed; filing turns them into an issue, a clarification, a page note or a prompt, carrying the anchor (`--anchor-json`).
R3: A prompt sends the annotations to an agent session, which writes a draft of the changed pages; the person reviews the draft as a compare and accepts it (a change issue is filed), revises it or discards it.
R4: When the page changes, an annotation is found again by its quoted text; if it moved it follows, if it changed it is marked stale, if it vanished it is marked orphaned.
X1: Spec Maintainer selects "within five seconds" in R-CAL-004 → Clarification → an issue on CallSheet-Spec citing R-CAL-004.C3 with the quote.
