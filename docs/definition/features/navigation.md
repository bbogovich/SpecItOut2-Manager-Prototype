---
title: "Features: Inbox, navigation and sittings"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.NAV
---

# Features: Inbox, navigation and sittings

**App:** Shared kit. **Stage:** Throughout.

### F-NAV-1 — One inbox of decisions across the workspace

**Requires:** F-SUITE-2

**Problem.** Decisions wait in many projects and many tools; a person who works alone or in several roles never knows what is waiting on them.

**Change.** One inbox gathers every waiting decision for the role the person is acting in, shows the evidence, and lets them decide in one sitting. Every app shows the same inbox.

**F-NAV-1.UC-1 — Decide what waits on me**

**Actor:** Any person holding a role in the workspace.

**Precondition:** A workspace with projects is open.

**Goal:** See every decision waiting on the role I act in, with its evidence, and decide it.

**Outcome:** Each decision is recorded with the role; nothing waits on me unseen.

**F-NAV-1.UC-2 — Decide a run of gates in one sitting**

**Actor:** PER-SOLO, PER-PO.

**Precondition:** Several gates in a row fall to the same person.

**Goal:** Take the consecutive decisions without losing the thread.

**Outcome:** Each gate has its own record.

**F-NAV-1.UC-3 — Act in one role at a time**

**Actor:** A person who holds several roles.

**Precondition:** The person holds more than one role in a project.

**Goal:** Focus the apps on one role.

**Outcome:** The inbox, the default place and the decisions all follow that role.

**F-NAV-1.UC-4 — Read what ran while I was away**

**Actor:** PER-SOLO.

**Precondition:** An automatic flow ran unattended.

**Goal:** Learn what ran, what passed and what waits.

**Outcome:** The person knows the state without reading logs.

### F-NAV-2 — Open any ID, quick open and search

**Requires:** F-SUITE-2

**Problem.** Items cite each other by ID across projects, and finding the one cited costs a search in the right place.

**Change.** Any ID opens its item, from anywhere; any text finds items across the whole workspace.

**F-NAV-2.UC-1 — Open an item from its ID**

**Actor:** Any person.

**Precondition:** A workspace with projects is open.

**Goal:** Get to the item an ID names.

**Outcome:** The item is open, with its status and trace.

**F-NAV-2.UC-2 — Find something by text**

**Actor:** Any person.

**Precondition:** A workspace with projects is open.

**Goal:** Find the item that mentions a few words.

**Outcome:** The item is open; the person knows which project holds it.

### F-NAV-3 — Sittings with re-entry notes

**Requires:** F-SUITE-4

**Problem.** Work stops and starts; what was in mind when it stopped is gone when it starts again.

**Change.** A sitting ends with a short note and the next one starts by showing it, in whichever app the person opens.

**F-NAV-3.UC-1 — Pick up where I left off**

**Actor:** Any person, especially PER-SOLO.

**Precondition:** A workspace was used before.

**Goal:** Start work knowing where things stood.

**Outcome:** The person is at the last place with the last note in front of them.

**F-NAV-3.UC-2 — Leave a note for next time**

**Actor:** Any person; an agent may draft.

**Precondition:** A sitting is ending.

**Goal:** Leave where things stand, what is next and what is unclear.

**Outcome:** A note is kept for the next sitting.

### F-NAV-4 — Notifications

**Requires:** F-SUITE-3

**Problem.** Agents work while the person does something else; a question or a failure that waits unseen stalls the work.

**Change.** The suite notifies on exactly four kinds of events and takes the person straight to the item.

**F-NAV-4.UC-1 — Be told, and go straight to it**

**Actor:** Any person.

**Precondition:** An agent or a gate needs the person while they are away from the app.

**Goal:** Learn of it and act on it without searching.

**Outcome:** The person is on the item that waits.

### F-NAV-5 — File an issue in any project

**Requires:** F-SUITE-2

**Problem.** Noticing a problem and filing it are in different places, so problems are not filed.

**Change.** Filing is available everywhere in the suite, defaults to the context, routes the issue and keeps the draft.

**F-NAV-5.UC-1 — File an issue wherever I am**

**Actor:** Any person.

**Precondition:** A workspace with projects is open.

**Goal:** Record a need, a defect or an unclear passage in the right project.

**Outcome:** An issue exists in the right project and the person is back to what they were doing.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
