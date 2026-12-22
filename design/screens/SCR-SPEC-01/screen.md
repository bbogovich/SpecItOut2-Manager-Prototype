---
id: SCR-SPEC-01
title: Specification document with annotations
status: active
version: 0.1.2
rev: 2
maturity: draft
area: SPEC
kind: View
serves: [F-SPEC-3, F-SPEC-4]
satisfies: [F-SPEC-3.AC2, F-SPEC-3.AC3, F-SPEC-4.AC4, F-SPEC-4.AC5]
uses: [SCR-DOC-01, PAT-6, PAT-4, ST-8]
source: [SRC-2#SCR-SPEC-01, SRC-10#annotations]
hash: ab66fba71ff2
pins: [definition@0.2.0]
refs: [DLG-DOC-01, DLG-TRC-01, UC-SPEC-03]
---

E1: Page bar | the page's path in the specification and its version | the breadcrumb opens the sections of the page; Annotations shows or hides the layer
E2: Annotated text | the requirement text as rendered by the specification site | selection opens the annotation composer (DLG-DOC-01); an annotated passage is highlighted; clicking one selects its note
E3: Side pane | Annotations, History and Cited by for the requirement in view | Annotations lists unfiled and filed notes; History lists versions and change records; Cited by lists citing items with suspects marked
S1: state unbuilt: no site is built for this version → "Build the site" runs `sio-docs build` and shows its output
S2: state moved: an annotation's quote no longer matches after a rebuild → the note is listed as moved with the old quote and the nearest passage
S3: state stale: the build failed → banner with the failed command and Retry (PAT-5)
I1: entry: Specify in the view picker (⌘2) then a requirement; any requirement ID chip in the suite opens it here
I2: File as clarification on a note creates the clarification issue (UC-SPEC-03); the note then shows its issue chip
I3: a row in Cited by opens the item; a suspect row offers Confirm unchanged (DLG-TRC-01)
I4: Compare opens two versions of the requirement against each other
A1: Highlights are also marked by an underline and listed in the side pane, so colour is not the only cue
