---
title: "Features: Documentation sites and annotation"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.DOC
---

# Features: Documentation sites and annotation

**App:** Shared kit. **Stage:** Throughout.

### F-DOC-1 — Read any tier's site without changing the repository

**Problem.** Reading a project's documentation means building it by hand, finding where the output went, and knowing which version you are on. Tools that build into the repository leave it dirty.

**Change.** Every tier's site opens in the app at the version the person chooses, built outside the repository, with every block tied to its source.

**F-DOC-1.UC-1 — Read a documentation site**

**Actor:** All personas

**Precondition:** A project with at least one documentation tier is in the workspace.

**Goal:** Read a tier's site at the version I choose.

**Outcome:** The person read the site; the repository did not change.

### F-DOC-2 — Annotate a passage

**Requires:** F-DOC-1

**Problem.** A comment on a document is worth little if the document changes and nobody can tell what the comment was about.

**Change.** A mark carries its own quote and context, so a comment can always be understood and found.

**F-DOC-2.UC-1 — Annotate a passage**

**Actor:** All personas

**Precondition:** A documentation page is open.

**Goal:** Mark the passage I want to comment on.

**Outcome:** The passage is marked with a comment draft; nothing has left the person's machine.

### F-DOC-3 — Turn annotations into issues, notes and agent work

**Requires:** F-DOC-2

**Problem.** Review comments get lost in chat, or get applied by an agent without anyone seeing exactly what changed.

**Change.** Every mark leaves as something the process already knows how to handle, and an agent's draft is a proposal the person reads first.

**F-DOC-3.UC-1 — File marks as an issue, question or note**

**Actor:** PER-PO, PER-SM, PER-DEV, PER-UX

**Precondition:** One or more marks exist.

**Goal:** Send my marks where they belong.

**Outcome:** Each mark became an issue, note or prompt carrying its anchor.

**F-DOC-3.UC-2 — Have an agent draft the change**

**Actor:** PER-PO, PER-SM, PER-SOLO

**Precondition:** Marks asking for a change exist, and a session can start.

**Goal:** Get a draft of the change, read it, and decide.

**Outcome:** A draft was accepted into an issue, revised or discarded; no page changed.

### F-DOC-4 — Annotations follow edits; see what changed

**Requires:** F-DOC-2

**Problem.** A comment pinned to a line number points at the wrong sentence after the next edit, and nobody notices.

**Change.** Marks are compared with the page every time it changes, and the reader sees what is new since their last visit.

**F-DOC-4.UC-1 — Keep my marks true after edits**

**Actor:** All personas

**Precondition:** Marks exist on a page that has since changed.

**Goal:** Know which marks still hold and fix the rest.

**Outcome:** Every mark either follows its text or is flagged, none points silently at the wrong place.

**F-DOC-4.UC-2 — See what changed since I last looked**

**Actor:** All personas

**Precondition:** A site I read before has a newer version.

**Goal:** See exactly what is new.

**Outcome:** The changed pages and blocks were marked, and my last-look point moved on.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
