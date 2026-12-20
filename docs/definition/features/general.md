---
title: "Features: Rules for every app"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.GEN
---

# Features: Rules for every app

**App:** Suite. **Stage:** Throughout.

### F-GEN-1 — Decisions belong to people

**Requires:** F-SUITE-2

**Problem.** When several people and several agents work on one product, it is easy to lose track of who approved what, or to let an agent's output stand in for a person's decision.

**Change.** Approval is always a person's act, recorded with who they are and the role they acted in. Agents do the preparation. Status is read from the project, so the apps and the plugins always agree.

**F-GEN-1.UC-1 — Take a decision as myself**

**Actor:** Any person holding a role in the project (PER-PO, PER-ARC, PER-DEV, PER-QA, PER-SOLO).

**Precondition:** The person holds at least one role in a project of an open workspace and an item waits on that role.

**Goal:** Approve, send back or reject an item, knowing the decision is recorded as theirs and in which role.

**Outcome:** The item moves on, and the record names the person, the role, the time and the evidence the person saw.

**F-GEN-1.UC-2 — Keep agents from deciding**

**Actor:** Any person who works with agents.

**Precondition:** An agent session is running in a project of the workspace.

**Goal:** Let agents do the preparation without any chance that one approves, rejects or waives something.

**Outcome:** What an agent proposes waits for a person; the status anyone sees is the status the project holds.

### F-GEN-2 — Native, quiet and accessible

**Problem.** Tools for several roles tend to show every person everything, in colour-coded clutter, and to interrupt for things that do not need a person.

**Change.** The apps look and behave like the Mac they run on, can be driven by keyboard and screen reader, show each role what it can act on, and speak only when something waits on a person.

**F-GEN-2.UC-1 — Use any app with my own settings and tools**

**Actor:** Any person, including one using the keyboard only or a screen reader.

**Precondition:** An app of the suite is installed and a workspace is open.

**Goal:** Do my work in the app with the input method, text size and appearance I use, and be disturbed only when something waits on me.

**Outcome:** The work is done without a pointer or colour vision where I do not have them, and without interruptions I did not choose.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
