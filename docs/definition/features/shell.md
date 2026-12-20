---
title: "Features: Window and shell"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.SHELL
---

# Features: Window and shell

**App:** Shared kit. **Stage:** Throughout.

### F-SHELL-1 — One window per workspace with the shared parts

**Requires:** F-SUITE-2

**Problem.** A person who works across projects, tiers and agents loses their bearings when each tool shows a different slice.

**Change.** One window per workspace shows the same parts in every app: the projects, the inbox, the agents, the library and, for the selected item, its status, trace and decisions.

**F-SHELL-1.UC-1 — Find my way around a workspace**

**Actor:** Any person.

**Precondition:** A workspace with at least one project exists.

**Goal:** See what is in the workspace, what waits and what the selected item is, from any app.

**Outcome:** The person is looking at the item they meant, with its status and history, without having searched for the window that holds it.

### F-SHELL-2 — Several windows

**Requires:** F-SHELL-1

**Problem.** Comparing two projects, or deciding as one role while reading as another, needs two views at once.

**Change.** Each window keeps its own context and role, all windows agree on what is decided, and they come back after a restart.

**F-SHELL-2.UC-1 — Work on two things side by side**

**Actor:** Any person.

**Precondition:** A workspace is open in one window.

**Goal:** Keep a second context open next to the first.

**Outcome:** Two windows show two contexts and agree about everything decided.

### F-SHELL-3 — App switching and context

**Requires:** F-SUITE-4

**Problem.** Work on one item spans apps; each switch costs the person their place and costs the next app its context.

**Change.** Items carry their context between apps, apps that are missing degrade to a read-only view with the command to run, and switching workspace or project puts the person back where they were.

**F-SHELL-3.UC-1 — Hand an item to the app that owns the work**

**Actor:** Any person.

**Precondition:** An item is in front of the person in one app and the work on it belongs to another.

**Goal:** Continue the work in the app built for it without searching for the item again.

**Outcome:** The other app is open on the item, in the same context; the person can come back to where they were.

**F-SHELL-3.UC-2 — Switch workspace or project without losing place**

**Actor:** Any person.

**Precondition:** The person works in more than one project or workspace.

**Goal:** Move between projects and workspaces and find each as left.

**Outcome:** Each project and workspace is where the person left it.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
