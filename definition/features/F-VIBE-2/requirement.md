---
id: F-VIBE-2
title: Change a prototype by prompting
status: active
version: 0.2.0
rev: 0
page: FEAT.VIBE
slot: features
order: 2
source: [SRC-4#14, SRC-4#vibe-change, SRC-4#vibe-plan]
requires: [F-VIBE-1]
hash: ca04dd95a6ab
---

G1: A person describes what they want in plain words, and the prototype's definition, design, specification and queued work follow, without the conversation writing any code.
C1: Each prompt is classified as a feature, a change, a bug, a refactor or a question, and a question is answered with no document changed.
C2: A prompt that is not clear enough gets a question back before any item is written.
C3: Features and changes are defined, designed when they have a user interface, and specified with test cases; the work is filed as issues ready to run, each quoting the prompt.
C4: After each prompt the person sees which documents and issues it created or changed.
C5: A document the person already has (a brief, notes, a long message) is taken in as a source and turned into an ordered plan of issues grouped in milestones, with dependencies, and queued.
AC1: A prompt that asks for work leaves new or changed documents and at least one issue ready to run (UC-1).
AC2: No source file changes while a prompt is handled; code changes only when a queued issue runs (UC-1).
AC3: Each filed issue quotes the prompt verbatim and cites the requirements it implements (UC-1).
AC4: A vague prompt gets a question first, and no item is written before it is answered (UC-1).
AC5: The items a prompt created or changed are listed with their identifiers after the prompt is handled (UC-1).
AC6: Taking in a document produces a source record, a plan, issues with milestones and dependencies, and queued entries in plan order (UC-2).
N1: Built by the `vibe-change` and `vibe-plan` skills in a chat session; a minor release of the documents per prompt.
