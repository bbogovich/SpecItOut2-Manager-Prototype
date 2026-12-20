---
title: "Features: Specify"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.SPEC
---

# Features: Specify

**App:** SpecItOut. **Stage:** Specify.

### F-SPEC-1 — Pick up pushed requirements as batches

**Requires:** F-DEF-2

**Problem.** The specification maintainer must learn from the definition what has changed. A push that arrives as scattered issues loses the work item it served.

**Change.** Pushed requirements are grouped as a batch per work item with their source version, so the maintainer starts from what arrived and why.

**F-SPEC-1.UC-1 — See what arrived and why**

**Actor:** PER-SM

**Precondition:** A definition change set has been applied and pushed to this specification.

**Goal:** Find the batch of pushed requirements for a work item and any other issues waiting.

**Outcome:** The maintainer knows what each batch contains and which are ready to draft.

### F-SPEC-2 — Refine drafted requirements with agents

**Requires:** F-SPEC-1

**Problem.** Requirements drafted from a feature are rarely precise on the first pass, and an unchecked edit to approved text breaks the specification's guarantees.

**Change.** Agents draft on a working branch and a reviewer checks them. The maintainer refines against the base, with the checker's findings, until the set is ready for the architect.

**F-SPEC-2.UC-1 — Refine drafts until they are ready**

**Actor:** PER-SM with specification agents.

**Precondition:** A batch has been taken into drafting.

**Goal:** Make each drafted requirement precise and consistent and see it against the base.

**Outcome:** The change set's drafts pass the check and are marked ready for the architect's decision.

### F-SPEC-3 — Annotate the rendered specification to file a clarification

**Requires:** F-SPEC-1

**Problem.** Questions about a requirement arrive as chat messages that name a page loosely. The maintainer cannot tell which sentence was meant, or whether it changed since.

**Change.** A reader selects the sentence. The note is anchored to the quoted text and version and filed as a clarification that travels with the work.

**F-SPEC-3.UC-1 — Raise a question on the text itself**

**Actor:** PER-SM or PER-ARC.

**Precondition:** A specification site is built and open.

**Goal:** Mark text that is unclear and file it as a clarification anchored to that text.

**Outcome:** A clarification issue exists with the quote and version, in the work item's batch.

### F-SPEC-4 — Approve and apply change sets with versions, history and suspects

**Requires:** F-SPEC-2

**Problem.** A specification that changes silently cannot be trusted. Each change needs one accountable decision, a new version and a trail from every requirement to what depends on it.

**Change.** The architect decides a change set once. Applying it moves the version and writes the records, and what cites the changed text is marked suspect.

**F-SPEC-4.UC-1 — Decide a change set**

**Actor:** PER-ARC

**Precondition:** A change set has drafts marked ready and passing the check.

**Goal:** Approve or reject all the drafts together with their evidence.

**Outcome:** The decision is recorded and the approved drafts are applied under a new version.

**F-SPEC-4.UC-2 — Read a requirement's history**

**Actor:** PER-SM

**Precondition:** A requirement has been applied at least once.

**Goal:** See how a requirement came to say what it says and what depends on it.

**Outcome:** The maintainer has read its versions, records and citing items.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
