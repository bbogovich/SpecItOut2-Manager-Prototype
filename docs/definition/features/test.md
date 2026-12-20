---
title: "Features: Verify"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.TEST
---

# Features: Verify

**App:** BuildItOut. **Stage:** Test.

### F-TEST-1 — Run verification items with evidence

**Requires:** F-SUITE-1

**Problem.** Testers keep steps, results and screenshots in separate places, and a failed item can be turned to passed with no new evidence.

**Change.** The item, its steps, its observed result and its evidence are kept together, and a result changes only with evidence.

**F-TEST-1.UC-1 — Run a verification item**

**Actor:** PER-QA

**Precondition:** A build exists and the work item has verification items.

**Goal:** Record what happened when following the steps.

**Outcome:** The item has a result with evidence.

**F-TEST-1.UC-2 — Waive a verification item**

**Actor:** PER-QA, as QA lead

**Precondition:** An item cannot or need not be run.

**Goal:** Waive it with a reason.

**Outcome:** The waiver is listed in the readiness report.

### F-TEST-2 — File a bug that inherits the trace

**Requires:** F-SUITE-1

**Problem.** Bug reports lose the item, requirement and steps that produced them, and the developer asks the tester for them again.

**Change.** A bug filed from a failed item carries every reference; an exploratory bug carries the observation and its evidence.

**F-TEST-2.UC-1 — File a bug from a failed item**

**Actor:** PER-QA

**Precondition:** An item has failed.

**Goal:** File a bug that inherits every reference.

**Outcome:** A bug at triage cites the item and its requirement.

**F-TEST-2.UC-2 — File an exploratory bug**

**Actor:** PER-QA

**Precondition:** The tester found a fault outside any item.

**Goal:** File it with an observation and evidence.

**Outcome:** A bug at triage with evidence exists.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
