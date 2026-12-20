---
id: F-DOC-3
title: Turn annotations into issues, notes and agent work
status: active
version: 0.2.0
rev: 0
page: FEAT.DOC
slot: features
order: 3
source: [SRC-2#UXD-6, SRC-10#review-batches, SRC-8#annotations, SRC-9#spec-editor]
requires: [F-DOC-2]
hash: 116b2e55dde8
---

G1: A person turns marks into the right artifact: an issue, a clarification question, a page note or a prompt to an agent, and reviews any agent's draft before it counts.
C1: A mark becomes a change request or correction issue, a clarification question, a page note, or a prompt for an agent, carrying its anchor.
C2: Several marks can be filed together as one issue.
C3: An agent can be asked to draft the change a batch of marks asks for; the draft is shown as a comparison against the current page.
C4: Accepting a draft files the change as an issue for the project's change process; it does not edit the page.
C5: A draft can be revised with further instructions or discarded.
AC1: Filing a mark as an issue creates an issue of the project that carries the mark's anchor (UC-1).
AC2: A page note appears for later readers of that page and is never edited (UC-1).
AC3: A person can select several marks and file them as one issue (UC-1).
AC4: An agent's draft is shown against the current page with every change visible before the person decides (UC-2).
AC5: Accepting a draft changes no page; discarding it leaves no trace in the project (UC-2).
A1: F-DOC-2
N1: Requires the issue client's `--anchor-json` and `notes add --anchor-json` options.
