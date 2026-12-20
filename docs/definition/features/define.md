---
title: "Features: Define features and changes"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.DEF
---

# Features: Define features and changes

**App:** SpecItOut. **Stage:** Define.

### F-DEF-1 — Capture features and change requests from a brief

**Problem.** A product owner has an idea or a complaint in a sentence or two. Turning it into criteria, use cases and a correctly typed request is slow, and doing it by hand invites a change request that says "revise" without saying what it replaces.

**Change.** The owner writes the brief and the suite files it. An agent drafts the wording and a reviewer checks it. Change requests carry their kind and what they supersede, so the checker and the owner see the same thing.

**F-DEF-1.UC-1 — Start a feature from a brief**

**Actor:** PER-PO with a definition agent.

**Precondition:** A definition project is open and the person is its product owner.

**Goal:** Give a short brief and get a proposed feature with drafted criteria, use cases and personas.

**Outcome:** The feature exists as a proposed work item with the brief preserved and a reviewed draft waiting for the owner.

**F-DEF-1.UC-2 — Ask for a change to an approved feature**

**Actor:** PER-PO with a definition agent.

**Precondition:** The feature is approved and applied in the definition.

**Goal:** State what should change, whether it adds to the feature or replaces criteria, and why.

**Outcome:** A change request exists, linked to the feature and the definition version, ready for review and approval as its own work item.

### F-DEF-2 — Review and approve drafts and answer clarification markers

**Requires:** F-DEF-1

**Problem.** An agent can draft a feature quickly, but a draft that nobody read becomes the definition. Questions the agent could not settle must reach the owner, and a decision must be a person's.

**Change.** The owner reads the draft against what is approved, answers the agent's questions, and decides once. The decision is recorded as theirs, and its consequences for dependent items are shown before it is taken.

**F-DEF-2.UC-1 — Review an agent draft**

**Actor:** PER-PO

**Precondition:** A draft is ready for review.

**Goal:** Read what the agent proposes against the approved wording and say what is wanted.

**Outcome:** The owner has read the draft with the reviewer's findings and either commented or is ready to decide.

**F-DEF-2.UC-2 — Answer an agent's question**

**Actor:** PER-PO with a definition agent.

**Precondition:** A draft carries clarification markers.

**Goal:** Answer each blocking question so the agent can finish the draft.

**Outcome:** Every marker has an answer, the draft is revised, and the item is ready for the gate.

**F-DEF-2.UC-3 — Decide the Define gate**

**Actor:** PER-PO

**Precondition:** A draft is ready and has no unanswered marker.

**Goal:** Approve or reject the feature or change request knowing what the decision will change.

**Outcome:** The decision is recorded with the person and role; an approval is applied and the definition version moves.

**F-DEF-2.UC-4 — Comment as a contributing stakeholder**

**Actor:** A stakeholder who does not own the feature.

**Precondition:** A feature is under review.

**Goal:** Add a view to the review without deciding it.

**Outcome:** The comment is recorded and visible to the owner; the owner alone decides.

### F-DEF-3 — Follow work items by derived status

**Requires:** F-DEF-1

**Problem.** A product owner asks "where is feature 12?" and gets an answer from three tools. A tracker whose cards can be dragged also lies: a card moved to Done by hand is not done.

**Change.** One place shows every work item in the stage it has actually reached, with overlays for what needs attention. The only way to move a card is to do the work that moves it.

**F-DEF-3.UC-1 — See where every feature stands**

**Actor:** PER-PO

**Precondition:** A product with at least one work item is open.

**Goal:** See each feature and change request in its true stage with what blocks it.

**Outcome:** The owner knows what moves next and what needs a decision.

**F-DEF-3.UC-2 — Find out why a card is where it is**

**Actor:** PER-PO

**Precondition:** A card is shown.

**Goal:** Follow a card to the label, issue or commit that placed it.

**Outcome:** The owner can explain the card's stage and its overlays to someone else.

### F-DEF-4 — Hold, resume and withdraw work items

**Requires:** F-DEF-3

**Problem.** Priorities change. Work that is paused or dropped must stop consuming attention without losing its history, and the people holding downstream issues must hear about it.

**Change.** The owner holds, resumes or withdraws a work item with a reason. A withdrawal says first what it will close and what has already been merged.

**F-DEF-4.UC-1 — Set work aside and bring it back**

**Actor:** PER-PO

**Precondition:** A work item is in an active stage.

**Goal:** Take an item out of the active stages without losing it, and restore it unchanged.

**Outcome:** The item is on hold with a reason, then back in its former state.

**F-DEF-4.UC-2 — Withdraw a work item**

**Actor:** PER-PO and PER-DEV.

**Precondition:** A work item is not delivered.

**Goal:** Drop an item and clear its downstream work.

**Outcome:** The item is withdrawn, downstream issues are closed as not planned and the developer has been told of any merged code.

### F-DEF-5 — Ingest sources, run research spikes and maintain the definition's context

**Requires:** F-DEF-1

**Problem.** Requirements often arrive as documents and questions, not as sentences to file. Without a trace to the source, a feature cannot be checked against what the stakeholder wrote.

**Change.** Sources and questions go through agents that propose items with their origin attached, and revised sources raise suspects instead of silently diverging.

**F-DEF-5.UC-1 — Turn stakeholder documents into proposed items**

**Actor:** PER-PO with an ingest agent.

**Precondition:** A source document exists.

**Goal:** Get proposed features and change requests, each traced to its passage.

**Outcome:** Proposed items exist with citations; nothing is approved.

**F-DEF-5.UC-2 — Re-ingest a revised source**

**Actor:** PER-PO with an ingest agent.

**Precondition:** A source was ingested before.

**Goal:** See what changed in a revised source and which items it affects.

**Outcome:** Changed passages are listed and the items that cite them are suspect.

**F-DEF-5.UC-3 — Ask a research question**

**Actor:** PER-PO with a researcher agent.

**Precondition:** A definition project is open.

**Goal:** Get a sourced answer to one question within a time box.

**Outcome:** A context page exists, with a decision record when the question settled a decision.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
