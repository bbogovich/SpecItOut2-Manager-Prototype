---
title: "Features: Cost and process reports"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.CST
---

# Features: Cost and process reports

**App:** SpecItOut. **Stage:** Throughout.

### F-CST-1 — Cost per issue, requirement and model

**Problem.** Agent work costs real money and nobody can say what a requirement cost.

**Change.** Cost reports by every dimension the cost client records.

**F-CST-1.UC-1 — See what the work cost**

**Actor:** PER-DEV, PER-PO, PER-SOLO, PER-ARC

**Precondition:** Recorded costs exist.

**Goal:** Know cost per issue, requirement and model.

**Outcome:** I could answer what a requirement cost.

### F-CST-2 — Process health

**Requires:** F-CST-1

**Problem.** A process that looks fine can need three human touches per item where the plan allows one.

**Change.** Process health is measured, not guessed.

**F-CST-2.UC-1 — Review process health**

**Actor:** PER-SOLO, PER-SM

**Precondition:** A project with finished work.

**Goal:** See where work waits.

**Outcome:** I knew what slows the work.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
