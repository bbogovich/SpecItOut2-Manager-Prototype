---
id: F-DEF-2
title: Review and approve drafts and answer clarification markers
status: active
version: 0.2.0
rev: 0
page: FEAT.DEF
slot: features
order: 2
source: [SRC-2#UC-DEF-03, SRC-2#UC-DEF-04, SRC-2#UC-DEF-07, SRC-2#UC-DEF-09, SRC-2#UC-DEF-15, SRC-2#UXD-19]
requires: [F-DEF-1]
hash: 2b795a17ea0b
---

G1: The product owner reads an agent's draft, answers the agent's questions and decides the Define gate; nothing is approved without that decision.
C1: A draft is shown against the current approved wording, with the reviewer's findings and the agent's reasoning, so the owner reads only what changes.
C2: An agent's question is a clarification marker in the draft; the owner answers it where it is asked and the agent revises.
C3: A draft with an unanswered marker cannot be approved.
C4: Approval and rejection are the owner's alone and are recorded with the person and the acting role; an agent cannot approve.
C5: Before approval the owner sees what the decision will make suspect: designs, requirements and tests that cite a criterion the change replaces.
C6: After approval the change is applied: the definition version moves, and design issues are filed for the user-interface items that changed.
C7: A contributing stakeholder can comment on a feature they do not own; only the owner approves.
C8: A named tie-breaker can decide between stakeholders who disagree (V2).
AC1: A feature with a blocking marker shows what is unanswered, and approval is unavailable until each marker is answered (UC-2).
AC2: Approval records the person and the acting role, and the item leaves the owner's waiting list (UC-3).
AC3: No agent command can set a feature to approved (UC-3).
AC4: After approval the definition version is higher than before and every changed user-interface item has a design issue (UC-3).
AC5: Before an approval that replaces criteria, the owner can read the list of items that will become suspect (UC-3).
AC6: A comment from a contributing stakeholder is recorded with its author and does not change the feature's state (UC-4).
AC7: The agent's text is shown against the current text with changed lines marked (UC-1).
A1: F-DEF-3
A2: F-SPEC-1
N1: The plugins have the label needs-clarification for a parked question and feedback-provided for the answer; the draft's marker syntax is the plugin's own.
