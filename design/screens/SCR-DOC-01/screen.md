---
id: SCR-DOC-01
title: Documentation site viewer
status: active
version: 0.1.2
rev: 2
maturity: draft
area: DOC
kind: View
serves: [F-DOC-1, F-DOC-2, F-DOC-4]
satisfies: [F-DOC-1.AC2, F-DOC-1.AC3, F-DOC-1.AC4, F-DOC-2.AC1, F-DOC-4.AC4]
uses: [APP-6, PAT-6, PAT-9]
source: [SRC-2#SCR-DOC-01, SRC-8#docs, SRC-10#annotations]
hash: 9f493433475a
pins: [definition@0.2.0]
refs: [DLG-CMN-04, UC-DOC-02, UC-DOC-03, UC-DOC-06]
---

E1: Toolbar | the project's tiers and versions | tier picker; version picker (Current, released versions, Unreleased); Changes toggle shows what changed since the last look; Annotate toggle arms annotation (⇧⌘A)
E2: Page list | the site's navigation | a dot on pages changed since the last look; an amber mark on pages with annotations
E3: Page | the built site in a web view | links inside the site stay; links outside open in the system browser; changed blocks show a green bar
E4: Annotated block | the person's annotations | amber bar and tint; a selected annotation scrolls to its block
E5: Annotation list | the annotations on this page | each row shows kind, first words and state (draft, filed, stale); File… sends the selected ones (UC-DOC-03)
S1: state building: the first build → progress with the client's command
S2: state failed: the build failed → the client's error with Show log and Retry; the last good build remains (DLG-CMN-04)
S3: state pinned: an older version → banner "Pinned: 1.1.0 — read-only" and annotation is off
S4: state no site: the project has no documentation tier → "This project has no documentation" with the tiers it could have
S5: state stale annotations: marks needing attention → the list header shows "1 needs attention" (UC-DOC-06)
I1: entry: Docs in the sidebar (⌘D); a doc link from an ID chip; Open site from a project row
I2: Annotate on: blocks outline on hover; click marks a block; selecting text and choosing Annotate marks the selection (UC-DOC-02)
I3: Clicking an annotation in the list scrolls the page to it; clicking a filed chip opens the issue
I4: ⌘F finds in the page; ⌘[ and ⌘] go back and forward
A1: The page is exposed to VoiceOver as the site renders it; annotation bars are described as "annotation, change request"
