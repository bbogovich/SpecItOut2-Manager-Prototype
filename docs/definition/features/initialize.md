---
title: "Features: Initialize projects"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.INIT
---

# Features: Initialize projects

**App:** SpecItOut. **Stage:** Initialize.

### F-INIT-1 — Initialize a product and its tiers

**Requires:** F-SUITE-1, F-SET-2

**Problem.** Initializing a product creates many repositories, branches and manifests. A wrong layout is costly to undo, and an agent should not create them unseen.

**Change.** The person describes the product, sees the full plan as a dry run and confirms it; only then is it applied. The new projects arrive in the workspace ready to use.

**F-INIT-1.UC-1 — Start a new product**

**Actor:** PER-SOLO

**Precondition:** The prerequisites are ok and a folder exists for the product.

**Goal:** Create a product's tiers in the layout that fits and begin work.

**Outcome:** The projects exist, the workspace lists them and the plugin is enabled in each.

**F-INIT-1.UC-2 — Confirm what initialization will create**

**Actor:** PER-DEV

**Precondition:** A dry run plan is shown.

**Goal:** Decide knowingly whether the plan is what is wanted.

**Outcome:** The plan is confirmed or declined by a person and recorded.

**F-INIT-1.UC-3 — Create a domain and register components**

**Actor:** PER-ARC

**Precondition:** A product exists or is planned.

**Goal:** Keep one registry of components, consumers and codes.

**Outcome:** The domain project lists the registered components.

### F-INIT-2 — Initialize an implementation project and set its pins

**Requires:** F-INIT-1

**Problem.** An implementation project begins from a template and from facts about the platform. It must also say which version of the specification it builds against, or its work cannot be traced.

**Change.** The developer describes the project, picks from matching templates, sees the dry run, and later moves the pin with the effect shown first.

**F-INIT-2.UC-1 — Start an implementation project from a template**

**Actor:** PER-DEV

**Precondition:** A specification exists.

**Goal:** Lay down an implementation project that fits its platform.

**Outcome:** The project exists with its profiles, in the workspace.

**F-INIT-2.UC-2 — Set or move a pin**

**Actor:** PER-DEV

**Precondition:** An implementation or specification project exists.

**Goal:** Say which upstream version the project builds against.

**Outcome:** The pin is changed and the suspect count is known.

### F-INIT-3 — Start a prototype and adopt a graduated one

**Requires:** F-INIT-1

**Problem.** A prototype starts from an idea, not a specification. Starting one should be as quick as typing the idea, and the idea must be kept as the record it began from.

**Change.** The person types the idea and the basics, sees the plan, and the prototype is created and opened in the prototype app. A graduated prototype can later be adopted without changing it.

**F-INIT-3.UC-1 — Start a prototype from an idea**

**Actor:** PER-PROTO

**Precondition:** The prerequisites are ok.

**Goal:** Begin a prototype by describing it in a paragraph.

**Outcome:** A prototype exists whose first source is the paragraph.

**F-INIT-3.UC-2 — Adopt a graduated prototype**

**Actor:** PER-SOLO

**Precondition:** A prototype is graduated and its SpecItOut repositories exist.

**Goal:** Carry the prototype's knowledge into the new projects.

**Outcome:** Features and requirements cite their prototype origin.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
