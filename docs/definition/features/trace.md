---
title: "Features: Trace"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.TRC
---

# Features: Trace

**App:** Shared kit. **Stage:** Throughout.

### F-TRC-1 — Trace forward and backward

**Problem.** Knowing why a line of code exists, or what a feature turned into, takes searching four tools by hand.

**Change.** One trace shows every link in both directions.

**F-TRC-1.UC-1 — Trace a feature forward**

**Actor:** All personas

**Precondition:** A feature or requirement exists.

**Goal:** Follow it to everything built from it.

**Outcome:** I saw every downstream item and what is missing.

**F-TRC-1.UC-2 — Trace code back to its reason**

**Actor:** PER-DEV, PER-QA, PER-ARC

**Precondition:** A file, symbol or commit.

**Goal:** Find the requirement, design and feature that explain it.

**Outcome:** I knew why the code exists.

### F-TRC-2 — Gaps and suspects

**Requires:** F-TRC-1

**Problem.** When something upstream changes, downstream items quietly become wrong. Nobody finds out until the build fails.

**Change.** Gaps and suspects are listed with owners, and settling one leaves a record.

**F-TRC-2.UC-1 — Find gaps**

**Actor:** PER-ARC, PER-SM, PER-SOLO

**Precondition:** A project with requirements.

**Goal:** See what is not covered.

**Outcome:** The gap list was read and each gap was assigned or accepted.

**F-TRC-2.UC-2 — Confirm or clear suspects**

**Actor:** All owners

**Precondition:** Suspects exist on items I own.

**Goal:** Decide, for each, that it still holds or must change.

**Outcome:** Each suspect was confirmed with a reason or became work.

### F-TRC-3 — Change log

**Requires:** F-TRC-1

**Problem.** The history of a specification is in release notes and git; neither answers what changed in F-12 and who approved it.

**Change.** A change log built from the tier's own change records.

**F-TRC-3.UC-1 — Browse a change log**

**Actor:** All personas

**Precondition:** A tier with released versions.

**Goal:** See what changed and open any change as a comparison.

**Outcome:** I knew what changed between two versions.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
