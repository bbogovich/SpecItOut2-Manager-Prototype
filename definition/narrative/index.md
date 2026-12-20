---
title: SpecItOut suite — definition
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: HOME
---

# SpecItOut suite — definition

What the SpecItOut apps are for, who they serve and what they do — never how they look (that is the
[design](../design/index.md)) or how they are built (the [specification](../specification/index.md)).

## Why it exists

SpecItOut and VibeItOut projects are run today from agent sessions: a person keeps several terminals, chat
sessions, browser tabs for documentation sites and forge pages open, and remembers which issue each session
is on, which decision is waiting, and what changed upstream (SRC-1). The plugins are complete without an app:
every step runs from an agent session through the plugin's commands. What is missing is one place that shows
the whole lifecycle of every project in a workspace, what waits on whom, and the agents at work, and that
lets each participant act on their part without hunting for the right window (SRC-1, SRC-3#s10).

## The suite

One app for everything would put the Product Owner, the designer, the architect, the developer and the
prototyper in one crowded window. The definition therefore describes **a suite of five focused apps over one
shared workspace** (SRC-11):

| App | For | Lifecycle stages it owns |
|---|---|---|
| **SpecItOut** | Product Owner, Spec Maintainer, Workspace owner; the hub for the solo developer | Setup, Initialize, Define, Specify, Accept and Deliver, Trace; documentation sites, the vault, cost reports |
| **MockItOut** | UX Designer | Design (mockitdown screens, flows, components) |
| **ArchItOut** | Architect | The architect bridge: verdicts, allocation, architect review, architecture items |
| **BuildItOut** | Developer, Reviewer, QA Tester | Implement, Review, Verify, Correct, for SpecItOut projects |
| **VibeItOut** | Prototyper | The whole VibeItOut flow: prompt, plan, run, answer, audit, graduate |

All five share one core (the plugins' clients, the workspace, issues and queue, documentation sites,
trace, agent sessions, the vault) and one UI kit (window, inbox, chips, gate sheet, agent dock), so every app
shows the same workspace, the same decisions waiting and the same running agents.

The apps are native on macOS first; Windows and Linux get an equivalent suite built on the same core (SRC-1).

## Goals for the first versions

1. One workspace shows every SpecItOut and VibeItOut project a person works on, with what each waits for.
2. Every decision waiting on a person is in one inbox, with its evidence, decided in the app that owns it.
3. Agent sessions run inside the apps, are visible from every app, and never lose their place when a person
   switches project, view or app.
4. Documentation sites are read and annotated in the app; an annotation becomes an issue or a prompt.
5. A prototype runs from prompt to as-built documents in VibeItOut and graduates into SpecItOut projects.
6. Everything the apps do can still be done from an agent session: the apps hold no process state.

## Not goals

- No app replaces the plugins, the issue store or the forge; no app writes issue, document or vault files
  except through the plugins' clients (SRC-5#s25).
- Not a code editor: files open in the developer's editor; the apps show diffs.
- Not a governance system: roles are recorded and filter the views; they are not enforced.
- MockItOut, ArchItOut, BuildItOut and VibeItOut are outlined in this definition; their full definitions live
  in their own repositories.

## How to read it

| Part | IDs |
|---|---|
| [Personas](personas.md) | `PER-…` |
| Features, one page per area | `F-<AREA>-n`, with acceptance criteria `F-…ACn` and goal-level use cases `F-…UC-n` |
| Sources | `SRC-n`: the developer's description and the proposals and apps this builds on |

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.1.0 | 2026-12-19 | Initialized |
| 0.2.0 | 2026-12-19 | Overview, the suite, goals and personas |
