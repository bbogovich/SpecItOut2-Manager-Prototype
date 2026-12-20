---
title: "Features: Design"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.DES
---

# Features: Design

**App:** MockItOut. **Stage:** Design.

### F-DES-1 — Design feature by feature in mockitdown

**Requires:** F-SUITE-1

**Problem.** Designs drawn without the feature's criteria beside them drift from what was asked.

**Change.** The designer starts from the feature, draws in one file in whichever view suits the moment, and every edit stays a draft until it is submitted.

**F-DES-1.UC-1 — Design a feature**

**Actor:** PER-UX

**Precondition:** A feature with criteria exists in the definition.

**Goal:** Draw the feature's screens, flows and components.

**Outcome:** A draft change holds the design, ready to submit.

### F-DES-2 — Revise by editing and compare

**Requires:** F-DES-1

**Problem.** A revised design is judged by memory of the old one.

**Change.** The revision is always shown against the current design, so approvers see what changed, not what exists.

**F-DES-2.UC-1 — Revise and compare**

**Actor:** PER-UX

**Precondition:** An approved design exists.

**Goal:** Change a design and let reviewers see exactly what changed.

**Outcome:** A submitted change with its comparison attached.

### F-DES-3 — Suspects and the reviewer's report

**Requires:** F-DES-1

**Problem.** A change to a feature quietly invalidates designs that nobody remembers citing it.

**Change.** Suspect designs are listed and settled one by one, and the reviewer's findings are handled the same way.

**F-DES-3.UC-1 — Settle suspect designs**

**Actor:** PER-UX

**Precondition:** A change request was applied.

**Goal:** Confirm or revise every design the change puts in doubt.

**Outcome:** No design stays suspect.

**F-DES-3.UC-2 — Resolve the reviewer's findings**

**Actor:** PER-UX

**Precondition:** The UX reviewer agent has reported on a design.

**Goal:** Answer each finding.

**Outcome:** Each finding is resolved or answered with a reason.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
