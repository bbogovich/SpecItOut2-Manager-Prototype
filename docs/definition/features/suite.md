---
title: "Features: The suite: five apps over one core"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.SUITE
---

# Features: The suite: five apps over one core

**App:** Suite. **Stage:** Throughout.

### F-SUITE-1 — Five focused apps over one workspace

**Problem.** One window for the Product Owner, the designer, the architect, the developer and the prototyper becomes crowded and modal; separate tools with no common ground lose the context the plugins already share.

**Change.** Five focused apps, each owning the stages of one kind of work, over one shared workspace, so each stays simple and all of them agree on what is happening.

**F-SUITE-1.UC-1 — Work in the app of my role**

**Actor:** Any persona.

**Precondition:** A workspace with projects is set up.

**Goal:** Do my part of the lifecycle in an app that shows only what that part needs.

**Outcome:** Each decision I take is taken in the app that owns it and recorded on the project.

**F-SUITE-1.UC-2 — Switch to the app of another role**

**Actor:** PER-SOLO, holding several roles.

**Precondition:** Two or more apps of the suite are installed.

**Goal:** Move from my current work to work another app owns without searching for it.

**Outcome:** The other app opens on the same workspace and item.

### F-SUITE-2 — One workspace and one inbox across the apps

**Requires:** F-SUITE-1

**Problem.** Decisions waiting in one project or one stage are invisible from the tool a person happens to have open.

**Change.** One local workspace and one inbox, read by every app of the suite.

**F-SUITE-2.UC-1 — Keep one set of projects**

**Actor:** PER-ADM.

**Precondition:** SpecItOut is installed.

**Goal:** Set up my projects once and see them in every app.

**Outcome:** Every app opens the same workspace.

**F-SUITE-2.UC-2 — See every decision that waits on me**

**Actor:** Any persona.

**Precondition:** A workspace is open.

**Goal:** Know everything that waits on me in any project and any app.

**Outcome:** Each waiting decision is listed once with the app that owns it.

### F-SUITE-3 — Agents visible and reachable from every app

**Requires:** F-SUITE-2

**Problem.** Agent chat sessions spread over terminal windows are easy to lose; a question waits for hours because nobody saw it.

**Change.** Sessions belong to the workspace, not to one app or window, and every app shows them and their state.

**F-SUITE-3.UC-1 — Keep track of every agent at work**

**Actor:** PER-SOLO, PER-DEV, PER-PROTO.

**Precondition:** Agents are running in one or more projects.

**Goal:** Know what every agent is doing without hunting for its window.

**Outcome:** Each session is visible with its state from any app.

**F-SUITE-3.UC-2 — Answer an agent that waits for me**

**Actor:** PER-DEV, PER-PROTO.

**Precondition:** An agent is waiting for input.

**Goal:** Notice and answer it quickly.

**Outcome:** The agent resumes; nothing waited unseen.

### F-SUITE-4 — Moving between apps without losing place

**Requires:** F-SUITE-1

**Problem.** Splitting the lifecycle across apps is only bearable if moving between them is one step and loses nothing.

**Change.** Every item has an address any app can open, and every app remembers where the person was.

**F-SUITE-4.UC-1 — Follow an item into another app**

**Actor:** Any persona.

**Precondition:** Two apps of the suite are installed.

**Goal:** Act on an item that belongs to another app's stage.

**Outcome:** The other app shows the item; I can come back.

**F-SUITE-4.UC-2 — Work without a sibling app**

**Actor:** Any persona.

**Precondition:** The owning app is not installed.

**Goal:** Still understand and act on the item.

**Outcome:** I see the item and the command that does the work.

### F-SUITE-5 — The apps hold no process state

**Requires:** F-SUITE-2

**Problem.** An app with its own copy of the process drifts from what the plugins, agents and forge say.

**Change.** The apps are thin clients: the projects and the plugins hold the truth; the apps show it and ask the plugins to change it.

**F-SUITE-5.UC-1 — Trust what the apps show**

**Actor:** Any persona.

**Precondition:** Agents and people change projects outside the apps.

**Goal:** See the same truth in the apps as in the terminal.

**Outcome:** The apps never contradict the projects.

### F-SUITE-6 — Windows and Linux equivalents on a shared core

**Requires:** F-SUITE-1

**Problem.** Some participants are not on a Mac; two independent rewrites of the logic would drift.

**Change.** Native apps per platform over one core library that holds every rule which does not depend on the platform.

**F-SUITE-6.UC-1 — Use the suite on Linux or Windows**

**Actor:** PER-DEV on Linux; PER-QA on Windows.

**Precondition:** The suite exists for their platform.

**Goal:** Do my part exactly as a colleague on a Mac does.

**Outcome:** Same projects, same states, same decisions.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
