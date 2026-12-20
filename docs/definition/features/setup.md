---
title: "Features: Workspace and app setup"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.SET
---

# Features: Workspace and app setup

**App:** SpecItOut. **Stage:** Throughout.

### F-SET-1 — Check and fix the machine's prerequisites

**Requires:** F-SUITE-1

**Problem.** The suite works only when git, an agent CLI, the plugins and their clients are present and configured correctly. Today a person finds out one failed command at a time.

**Change.** The suite checks all of them together, says what each is for and what is wrong, and offers the exact fix for the person to approve. The rest of the suite keeps working around a gap.

**F-SET-1.UC-1 — Get this machine ready**

**Actor:** PER-ADM

**Precondition:** The suite was just installed; nothing is configured.

**Goal:** Know what is missing for the suite to work and fix it.

**Outcome:** Every prerequisite is ok, or the person knows which functions are unavailable and why.

### F-SET-2 — Workspaces and the projects in them

**Requires:** F-SUITE-1

**Problem.** A person works on several projects at once, some SpecItOut projects and some prototypes, in different folders. Without a shared list, each tool has to be pointed at each project again, and a project with the wrong plugin enabled fails in confusing ways.

**Change.** The suite keeps one list of workspaces per person. It finds projects by their manifest, tells the two kinds apart, flags a wrong plugin setup and fixes it with the person's consent.

**F-SET-2.UC-1 — Set up a workspace with its projects**

**Actor:** PER-ADM

**Precondition:** The prerequisites are ok.

**Goal:** Group the projects one person works on and have them open correctly.

**Outcome:** The workspace lists the projects; none carries a plugin flag.

**F-SET-2.UC-2 — Fix a project's plugin**

**Actor:** PER-ADM

**Precondition:** A project is in the workspace with a plugin flag.

**Goal:** Make the project use the plugin its kind requires, and no other.

**Outcome:** The project's settings enable exactly the right plugin.

**F-SET-2.UC-3 — Take a project out of the working set**

**Actor:** PER-ADM

**Precondition:** A project is in a workspace.

**Goal:** Stop showing a project without changing it.

**Outcome:** The project is gone from the list; its repository is unchanged.

**F-SET-2.UC-4 — Move between workspaces**

**Actor:** all

**Precondition:** Two or more workspaces exist.

**Goal:** Change workspace or project and find each where it was left.

**Outcome:** The previous place of each is restored.

### F-SET-3 — Connect a forge and keep its token safe

**Requires:** F-SUITE-1

**Problem.** Issues live on a branch and a forge, and the forge needs a token with enough scope. A token pasted into a file or a log is a leak that outlives the project.

**Change.** The token goes into the Keychain once, is checked before it is saved, and is referred to by name. Forge choices and issue migration are shown before they are applied.

**F-SET-3.UC-1 — Connect the forge**

**Actor:** PER-ADM

**Precondition:** A forge account and a scoped token exist; the person is in the workspace.

**Goal:** Let issues of a project sync with the forge using a token kept safe.

**Outcome:** The project has a forge and the token is in the Keychain only.

### F-SET-4 — Roles, identities and the organization's people

**Requires:** F-SUITE-1

**Problem.** Every gate records who decided it and in which role. That needs one agreed list of who holds what, without putting real names and emails in repositories that may be public.

**Change.** Roles are kept in each project by handle; identities are kept in private organization data. Changes are shown first and recorded.

**F-SET-4.UC-1 — Say who holds which role**

**Actor:** PER-ADM

**Precondition:** A project is in the workspace.

**Goal:** Set the roles of a project by handle.

**Outcome:** `sdd.json` lists the right handles per role.

**F-SET-4.UC-2 — Keep the organization's people by alias**

**Actor:** PER-ADM

**Precondition:** The organization's private metadata exists or is to be created.

**Goal:** Keep real identities private while every document cites aliases.

**Outcome:** Documents show aliases; identities are only in private data.

**F-SET-4.UC-3 — Set the documentation-site audience**

**Actor:** PER-ADM

**Precondition:** A project has a documentation site.

**Goal:** Choose who may read the project's published site.

**Outcome:** The audience is set and publishing respects it.

**F-SET-4.UC-4 — Require signed approval of role changes**

**Actor:** PER-ADM

**Precondition:** Signing keys exist for the handles.

**Goal:** Make role and signer changes need a signed approval.

**Outcome:** A role change is accepted only with a valid signed approval.

### F-SET-5 — Agent hosts, models, preferences and process policy

**Requires:** F-SUITE-1

**Problem.** Agents differ in host, model and cost, and a session started in the wrong folder opens on a trust prompt or triggers privacy prompts. Preferences scattered per app would disagree.

**Change.** One place sets hosts, models, delegation, policy, pricing and preferences for the whole suite, and the suite starts sessions only where they are safe to start.

**F-SET-5.UC-1 — Choose agent hosts, models and delegation**

**Actor:** PER-ADM

**Precondition:** The agent CLI is installed.

**Goal:** Decide which agent runs which work with which model.

**Outcome:** Each project and agent has a visible host and model.

**F-SET-5.UC-2 — Set my preferences**

**Actor:** all

**Precondition:** The suite is running.

**Goal:** Make the apps look and notify the way the person wants.

**Outcome:** The preferences apply in every app.

**F-SET-5.UC-3 — Set the review policy and express lanes**

**Actor:** PER-ADM

**Precondition:** A workspace has projects.

**Goal:** Decide which gates a person must pass and which are automatic.

**Outcome:** Each gate has a visible setting, with warnings acknowledged.

**F-SET-5.UC-4 — Enter model prices**

**Actor:** PER-ADM

**Precondition:** Cost reports exist.

**Goal:** Show cost estimates in money.

**Outcome:** Priced models show money in cost views.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
