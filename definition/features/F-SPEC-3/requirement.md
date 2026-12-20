---
id: F-SPEC-3
title: Annotate the rendered specification to file a clarification
status: active
version: 0.2.0
rev: 0
page: FEAT.SPEC
slot: features
order: 3
source: [SRC-2#UC-SPEC-03, SRC-2#UXD-6, SRC-10#annotations, SRC-9#annotations]
requires: [F-SPEC-1]
hash: f18b6a2378ba
---

G1: A reader of the specification marks the exact text that is unclear or wrong and files a clarification that stays attached to it.
C1: A reader selects text in the rendered specification and writes a note; the note is kept locally as an unfiled annotation until the reader files it.
C2: A filed annotation becomes a clarification issue that carries the page, heading path, quoted text and specification version, and joins the work item the requirement belongs to.
C3: When the specification is rebuilt, annotations are found again by their quote; one whose text has moved or changed is marked as moved.
C4: A reader sees the existing annotations and clarifications on the page they read.
AC1: A filed annotation is a clarification issue citing the requirement and the quoted text (UC-1).
AC2: An unfiled annotation survives closing and reopening the application (UC-1).
AC3: After a rebuild each annotation is shown at its text or is marked as moved (UC-1).
AC4: A filed clarification appears in the batch of the work item its requirement serves (UC-1).
N1: Shared annotation behaviour belongs to the documentation viewer; this feature adds only the filing as a specification clarification.
