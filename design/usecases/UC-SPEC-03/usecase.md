---
id: UC-SPEC-03
title: Annotate the specification
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SPEC
persona: [PER-SM]
actors: [PER-ARC]
serves: [F-SPEC-3]
realizes: [F-SPEC-3.UC-1]
satisfies: [F-SPEC-3.AC1, F-SPEC-3.AC2, F-SPEC-3.AC3, F-SPEC-3.AC4]
screens: [SCR-SPEC-01, DLG-DOC-01]
source: [SRC-2#UC-SPEC-03, SRC-2#UXD-6, SRC-10#annotations]
hash: 0630eb50a270
pins: [definition@0.2.0]
---

G1: Select text in the rendered specification and file a clarification that joins the work item's batch.
P1: A specification site is built for the project's current version and the person is a Specification Maintainer or Architect.
T1: The person selects text in the rendered specification (SCR-SPEC-01) and presses ⇧⌘A, or chooses Annotate in the selection's popover.
S1: The annotation composer opens beside the selection (DLG-DOC-01) with the quoted text, the page and heading path, and the specification version.
S2: The person writes the note and chooses Save; the annotation is kept on this machine and appears highlighted on the page as unfiled.
S3: The person chooses File as clarification on the annotation; the composer shows the requirement it cites and the work item it will join.
S4: The app creates a specification issue of type clarification with the note, the quote, the anchor (page, heading path, quote, specification version) and a citation of the requirement (`sio issues create --type clarification --anchor-json …`).
S5: The annotation turns to filed and links to the issue; the clarification appears in the requirement's work item batch (SCR-SPEC-02).
X1: S4 — the quote lies in generated text (a requirement table built from clauses) → the clarification cites the requirement's ID instead of the page text.
X2: S5 — `sio` fails → the annotation stays unfiled with the failed command and Retry (PAT-5).
X3: S2 — the specification is rebuilt before filing and the quote no longer matches → the annotation is shown as moved with the nearest passage and the old quote; the person confirms or re-anchors.
O1: A clarification issue exists with the anchor and the person as author; the annotation records the issue number; unfiled annotations stay local only.
K1: None.
W1: `sio notes add --page specification/calendar/R-CAL-004 --anchor-json '{…}' --body "…"` then `sio notes promote ID --type clarification --title "…"` or `sio issues create --type clarification --anchor-json …`.
