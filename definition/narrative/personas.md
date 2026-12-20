---
title: Personas
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: PER
---

# Personas

Who the suite serves. Eight personas come from the SpecItOut-UX proposal (SRC-2#personas), where they were
drafted from the process roles and have not yet been checked with real users (SRC-2#UXQ-9): they are marked
**assumed**. The ninth, the Prototyper, is added here for VibeItOut projects, which that proposal left out
(SRC-1, SRC-4). Agents are actors in use cases, never personas: they draft, people decide.

Two staffing models are served by the same apps (SRC-2#personas): **solo**, where one developer holds every
role except, sometimes, the stakeholder's and switches focus with *Acting as*; and **team**, up to about four
people, each in the app of their role.

| ID | Persona | Home app | Also uses | Status |
|---|---|---|---|---|
| PER-PO | Product Owner (stakeholder) | SpecItOut | MockItOut (to look), BuildItOut (to try a build) | assumed |
| PER-UX | UX Designer | MockItOut | SpecItOut (features, inbox) | assumed |
| PER-ARC | Architect | ArchItOut | SpecItOut (specification approvals), BuildItOut (review) | assumed |
| PER-SM | Spec Maintainer | SpecItOut | ArchItOut (lens) | assumed |
| PER-DEV | Developer and reviewer | BuildItOut | SpecItOut (trace, docs) | assumed |
| PER-QA | QA Tester | BuildItOut | SpecItOut (trace) | assumed |
| PER-SOLO | Solo developer | SpecItOut (hub) | every app, by focus | assumed |
| PER-ADM | Workspace owner | SpecItOut | — | assumed |
| PER-PROTO | Prototyper | VibeItOut | SpecItOut (workspace, vault) | assumed |

## PER-PO · Product Owner

**Goal.** Get the right features built, accept them, and decide what ships, in as few sittings as possible
(SRC-2#product-owner).

- Says what is wanted once, as a feature or a change request, and reviews what an agent drafted from it.
- Decides the Define gate (feature or change request approved), approves designs after the architect's
  verdict, accepts work items by trying them, and decides release go or no-go.
- Owning and contributing stakeholders: only the owner of a feature approves it; a named tie-breaker settles
  conflicts. Without the apps, a stakeholder works on the forge only (SRC-2#UXD-25).
- Budget: at most three sittings per feature plus the release.

## PER-UX · UX Designer

**Goal.** Turn each feature into screens, flows and components that satisfy its criteria, and keep them
current as features change (SRC-2#ux-designer).

- Works feature by feature in MockItOut; shows a change as a changed design, compared with the current one.
- Confirms or revises designs a change made suspect; reads the UX reviewer agent's report.
- Owns no gate: the architect's verdict marks a design ready, the Product Owner approves it.

## PER-ARC · Architect

**Goal.** Bridge features to technical requirements: judge feasibility, assign work to the right
specifications, translate criteria and designs into requirements, declare spec-ready (SRC-2#architect).

- Gives the design verdict and allocation (required) and an optional, advisory feasibility evaluation.
- Runs the architect review of flagged features, reads the impact on architecture and data model, sends
  feedback, approves requirements and specification change sets, declares spec-ready per target.
- Watches what changed upstream; may waive a code review with a reason.

## PER-SM · Spec Maintainer

**Goal.** Keep requirements precise, placed, versioned and consistent with their sources (SRC-2#spec-maintainer).

- Picks up pushed requirements, refines what agents drafted, annotates the rendered specification to file
  clarifications in one gesture, and prepares change sets for the architect's approval.
- In a small team this is often the architect.

## PER-DEV · Developer and reviewer

**Goal.** Supervise agents through the queue, review each work item once, and fix what testing finds
(SRC-2#developer).

- Confirms initialization dry runs and pins, accepts batches, runs one clean agent session per issue and
  answers its questions, reviews a work item's changes once (acting as Reviewer), diagnoses bugs to the layer
  at fault and approves fixes, signs off verified issues, publishes sites.
- Budget: one "Verify" sitting per work item (review then QA, chained).

## PER-QA · QA Tester

**Goal.** Verify each work item against its requirements and file precise bugs (SRC-2#qa-tester).

- Runs verification items with clear steps against a build, records pass or fail with evidence, files a bug
  that carries the whole trace, waives an item only with a reason.

## PER-SOLO · Solo developer

**Goal.** Take a feature from idea to release alone with agents, with the fewest possible decisions and no lost
context (SRC-2#solo-developer). The primary user of the suite.

- Holds every role but, sometimes, the stakeholder's; switches focus with *Acting as*.
- Starts and ends each sitting with a re-entry note; decides chained gates in one sitting; reads cost.
- Uses SpecItOut as the hub and opens the other apps from it; the shared inbox and agent list follow them
  into every app.

## PER-ADM · Workspace owner

**Goal.** Get a workspace, its projects, forges, agents and the vault working, and keep them healthy
(SRC-2#workspace-admin).

- Not a process role and decides no gate. Installs, checks prerequisites, creates workspaces, adds and
  initializes projects, enables the right plugin per project, connects forges with tokens kept in the
  Keychain, sets roles by alias, configures agent hosts, models and pricing, and watches the vault.

## PER-PROTO · Prototyper

**Goal.** Turn an idea into a working prototype by describing it, and let agents build it one issue at a time,
with the documents kept as built (SRC-1, SRC-4#s14).

- Writes prompts; never approves anything, because a prototype has no gates (VibeItOut's automatic floors
  stand in for them).
- Watches the run queue, plays and pauses it, answers the questions agents park as `needs-clarification`,
  reads the as-built site, asks "prompt about this" on any document or code element, runs audits.
- Decides when a prototype graduates into SpecItOut projects; the prototype then stays frozen for reference.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created: eight personas from the UX proposal, the Prototyper added |
