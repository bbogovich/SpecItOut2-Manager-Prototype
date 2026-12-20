---
title: "Features: Agent sessions"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.SESS
---

# Features: Agent sessions

**App:** Shared kit. **Stage:** Throughout.

### F-SESS-1 — Agent sessions that outlive the view

**Problem.** People who work with an agent today juggle terminal windows and chat tabs: a session lives in one window, is lost when the window closes, and starts in whatever folder the terminal happened to be in.

**Change.** A session is a workspace-level object. It starts in the project folder with the right plugin, survives moving around the suite, and is listed and reachable from every app.

**F-SESS-1.UC-1 — Work with an agent in a project from any app**

**Actor:** PER-DEV, PER-SOLO, PER-PROTO, PER-PO, acting in any role

**Precondition:** A workspace with a project is open and the project's plugin settings are correct.

**Goal:** Start an agent session on a project, leave it to do other work, and come back to it, from this app or another.

**Outcome:** The agent kept working throughout; the person returned to the same session with its history.

**F-SESS-1.UC-2 — End a session**

**Actor:** Any person with a running session

**Precondition:** A session is running.

**Goal:** Stop or end a session deliberately and know that no session was lost by accident.

**Outcome:** The session ended on the person's request, and nothing running was dropped when the app closed.

### F-SESS-2 — Everyone sees what every agent is doing

**Requires:** F-SESS-1

**Problem.** Output scraping tells a terminal's text, not what an agent is doing. A prompt that looks like a permission request but is not, or the reverse, hides a waiting agent or invents one.

**Change.** State comes from hooks the agent itself fires. Output reading stays only as an honest fallback, labelled estimated.

**F-SESS-2.UC-1 — See what every agent is doing**

**Actor:** PER-DEV, PER-SOLO, PER-PROTO

**Precondition:** One or more sessions are running in the workspace.

**Goal:** See every session's state at a glance, in any app, and spot one that is stuck.

**Outcome:** The person knew which agents work, wait, idle or failed, without opening any of them.

### F-SESS-3 — A waiting agent is signalled and reachable

**Requires:** F-SESS-1, F-SESS-2

**Problem.** An agent that stops for permission and nobody notices costs the whole sitting. Some tools answer such prompts by sending keystrokes, which takes the decision away from the person.

**Change.** Waiting agents are marked and gathered in the inbox, one click from the person, who answers in the terminal or, for chat sessions, on a card whose buttons are their decision.

**F-SESS-3.UC-1 — Answer an agent that waits for me**

**Actor:** PER-DEV, PER-SOLO, PER-PROTO

**Precondition:** A session is waiting for the person.

**Goal:** Notice that an agent is waiting and answer it without hunting through windows.

**Outcome:** The agent continued on the person's own answer.

**F-SESS-3.UC-2 — Decide a permission request in a chat session**

**Actor:** PER-DEV, PER-SOLO, PER-PROTO

**Precondition:** A chat-transport session asks to run a tool.

**Goal:** Allow or deny the tool with the exact command in view.

**Outcome:** The tool ran or was refused on the person's decision.

### F-SESS-4 — Start agent work from an item by prompt file

**Requires:** F-SESS-1

**Problem.** Typing into a terminal with fixed pauses breaks when the agent is slow, when a dialog is showing, or when the screen changes between versions.

**Change.** The app writes what the agent should do into a file and gives the agent the file's path, once the session is ready for it.

**F-SESS-4.UC-1 — Hand an item to an agent**

**Actor:** PER-DEV, PER-SOLO, PER-PO, PER-PROTO

**Precondition:** An item the person may start work on, and a project whose plugin is set up correctly.

**Goal:** Start the right agent skill on an item and see it begin.

**Outcome:** The agent started from a prompt file, and the item shows work under way.

### F-SESS-5 — Cost and transcript for each session

**Requires:** F-SESS-1

**Problem.** Without a number next to a session, nobody knows what an agent spent, and a transcript that exists only in the terminal's scrollback is gone with the window.

**Change.** Every session shows its tokens and cost, and its transcript stays readable after it ends.

**F-SESS-5.UC-1 — Read what a session did and cost**

**Actor:** PER-DEV, PER-SOLO, PER-PO

**Precondition:** A session is running or has ended.

**Goal:** See what a session cost and read what it did.

**Outcome:** The person judged the session's value and could trace its work.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
