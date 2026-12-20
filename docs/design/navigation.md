# Inbox, navigation and sittings

**App:** Shared kit · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-NAV-01 Choose the acting role { #uc-nav-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [DLG-SHELL-02](shell.md#dlg-shell-02), [SCR-SHELL-01](shell.md#scr-shell-01) | — |

**Serves.** [F-NAV-1](../definition/features/navigation.md#f-nav-1-one-inbox-of-decisions-across-the-workspace) · **Satisfies.** F-NAV-1.AC6, F-GEN-1.AC2

**Goal.** Focus the window on one role: the default view, the inbox, the panes and the decision controls follow it.

**Preconditions.**

1. The person holds roles in the project of the current context (from the project's roles); a person with one role has nothing to choose.

**Trigger.** The person clicks "Acting as" in the toolbar, or chooses Go ▸ Acting as (⌥⌘R).

**Main success scenario.**

1. The Acting as menu lists the roles the person holds in this project, the current one checked, and the number of decisions waiting on each (DLG-SHELL-02).
2. The person chooses a role.
3. The window switches to that role's default place (APP-8); the inbox lists only what waits on that role; controls for other roles' decisions disappear (SCR-SHELL-01).
4. The person chooses "All my roles" to list the decisions of every role they hold, each row naming its role.

**Alternatives and exceptions.**

- **1a** the person holds one role → the toolbar shows the role as plain text and there is no menu.
- **1b** the project's roles cannot be read → the menu shows the last known roles with a banner naming the failed command (DLG-CMN-04).

**Postconditions and record.** The role is held by this window until changed, remembered for the project, and recorded on every decision taken in it (`--actor human:<alias>`, role in the record).

**Gate.** A person can act only in a role they hold; the menu offers no other (UXR-GEN-006).

**Without the app.** Roles are read from the project's `.specitout/sdd.json`; the plugins have no role switch, so a decision names its role in the comment the app writes (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-02 Work the inbox of decisions awaiting me { #uc-nav-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-SHELL-06](shell.md#scr-shell-06), [SCR-SHELL-04](shell.md#scr-shell-04), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-NAV-02](#fl-nav-02) |

**Serves.** [F-NAV-1](../definition/features/navigation.md#f-nav-1-one-inbox-of-decisions-across-the-workspace) · **Satisfies.** F-NAV-1.AC1, F-NAV-1.AC2, F-NAV-1.AC3, F-NAV-1.AC4

**Goal.** See every decision waiting on the acting role, with its evidence, and decide it in as few steps as possible.

**Preconditions.**

1. A workspace is open and the person holds at least one role in one of its projects.

**Trigger.** The person opens any app (the Inbox is the home view, APP-6), or chooses Inbox in the sidebar (⇧⌘I).

**Main success scenario.**

1. The Inbox lists the waiting decisions grouped by project, oldest waiting first, each with its kind, ID chip, title, age and owning app (SCR-SHELL-06).
2. The person selects a row; the inspector shows the evidence: the item, its diff or report, the checks that ran and what deciding it changes (SCR-SHELL-04).
3. For a decision this app owns, the person chooses Decide… (⌘↩) and the gate sheet opens (DLG-GATE-01, UC-GATE-01).
4. For a decision another app owns, the person chooses "Open in BuildItOut" (or the owning app's name); that app opens on the item (UC-NAV-11).
5. For a question an agent parked, the person chooses Answer…; the agent's session opens in the dock with the question in view (SCR-SESS-01).
6. After the decision the row leaves the list and the next row is selected.

**Alternatives and exceptions.**

- **1a** nothing waits → "Nothing waits on you as Developer" and the agents now working, with the next scheduled gates.
- **4a** the owning app is not installed → the item opens read-only here with the terminal command that does the work (UC-NAV-11).
- **2a** the evidence is missing (for example the review report was not generated) → the row is marked "Evidence missing" and Decide… is not offered; the inspector says what to run.
- **3a** the item changed since it was listed → the sheet shows "Changed meanwhile" and asks the person to review again before deciding (PAT-9).
- **1b** a project's list cannot be read → that project's group shows a banner naming the failed command with Retry and Show log (DLG-CMN-04); other groups stay usable.

**Postconditions and record.** Each decision is recorded on the item with the person and the role; the row leaves the inbox of every app.

**Gate.** The gate belongs to the item's stage; agents never decide (UXR-GEN-003).

**Without the app.** `sio issues list --label ready` or `vio issues list --label ready` per project, then the stage's skill in an agent session; a person approves with `--actor human:<alias>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-03 Open any ID { #uc-nav-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [DLG-SHELL-01](shell.md#dlg-shell-01), [SCR-SHELL-03](shell.md#scr-shell-03), [SCR-TRC-01](trace.md#scr-trc-01) | — |

**Serves.** [F-NAV-2](../definition/features/navigation.md#f-nav-2-open-any-id-quick-open-and-search) · **Satisfies.** F-NAV-2.AC1, F-NAV-2.AC2, F-NAV-2.AC4

**Goal.** Get from an identifier to the item it names, in any project, in one step.

**Preconditions.**

1. A workspace with projects is open.

**Trigger.** The person clicks an ID chip anywhere (PAT-4), or opens quick open (⌘K) and types or pastes an ID, or selects an ID in another application and chooses Services ▸ Look up in SpecItOut.

**Main success scenario.**

1. The ID is resolved: F-, UC-, SCR-, R-, #issue, V-, ADR- and qualified forms such as `CallSheet-Spec:R-CAL-004` (DLG-SHELL-01).
2. Clicking a chip opens the item in its home view; ⌘-click opens its trace (SCR-TRC-01); right-click offers Copy ID, Copy citation and Open on site.
3. Quick open shows the match at the top of the list; Return opens it.
4. When the item belongs to another app, the row says so and opens it there (UC-NAV-11).

**Alternatives and exceptions.**

- **1a** the ID matches in several projects → the list shows each with its project; the person chooses.
- **1b** the ID resolves to nothing → "No item with this ID" and the projects searched, with a button to search text instead (UC-NAV-04).
- **1c** a project could not be read → the result says which, naming the failed command (DLG-CMN-04).

**Postconditions and record.** The item is open with its derived status; nothing is changed or recorded.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio-docs show <ID>` or `vio-docs show <ID>`; `sio issues show <n>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-04 Search the workspace { #uc-nav-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [DLG-SHELL-01](shell.md#dlg-shell-01) | — |

**Serves.** [F-NAV-2](../definition/features/navigation.md#f-nav-2-open-any-id-quick-open-and-search) · **Satisfies.** F-NAV-2.AC3, F-NAV-2.AC5

**Goal.** Find a feature, requirement, issue, page or note by a few words, across every project.

**Preconditions.**

1. A workspace with projects is open.

**Trigger.** The person opens quick open (⌘K) and types text, or presses ⌘F in a list.

**Main success scenario.**

1. Results appear while the person types, in groups: Items, Issues, Pages, Notes; each shows its ID chip, title, a snippet and the project (DLG-SHELL-01).
2. The person narrows with a scope token typed in the field (`in:CallSheet-Spec`, `type:issue`) or the scope control.
3. The person selects a result with the arrow keys; the inspector shows a preview; Return opens the item.
4. ⌥Return opens the result in a new window (UC-SHELL-01).

**Alternatives and exceptions.**

- **1a** nothing matches → "No result for 'term'" with the scopes searched and an offer to widen the scope.
- **1b** the vault is not reachable → results omit notes and a line names the failed command (DLG-CMN-04).

**Postconditions and record.** The chosen item is open; nothing is recorded except the recent searches kept locally.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio-docs locate <text>`, `sio issues list`, `sio-vault search <text>` per project; the plugins have no one search command (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-05 Start or end a sitting with a re-entry note { #uc-nav-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | agent | — | [DLG-SHELL-04](shell.md#dlg-shell-04) | — |

**Serves.** [F-NAV-3](../definition/features/navigation.md#f-nav-3-sittings-with-re-entry-notes) · **Satisfies.** F-NAV-3.AC1, F-NAV-3.AC2, F-NAV-3.AC3, F-NAV-3.AC4

**Goal.** Open where the last sitting ended, and leave a note of where things stand, what is next and what is unclear.

**Preconditions.**

1. A workspace was used before, or the person is ending the current sitting.

**Trigger.** Opening a workspace starts a sitting; ending one is Session ▸ End Sitting (⇧⌘E), or closing the last window of the workspace.

**Main success scenario.**

1. On opening, the window restores the last view and selection of each project and the Re-entry note sheet shows the last note: where things stood, what was next, open questions (DLG-SHELL-04).
2. The person dismisses the note with Return, or edits it to keep it current.
3. On ending, the sheet opens with an empty note and the buttons "Draft with agent" and "Save".
4. "Draft with agent" starts a short session that reads the day's activity and proposes a note, shown in the sheet for editing (SCR-SESS-01).
5. The person edits the note and chooses Save.

**Alternatives and exceptions.**

- **1a** no earlier note → the window opens at the Inbox without a sheet.
- **4a** the agent session fails or the project is not trusted → the sheet keeps the person's text and shows why (DLG-CMN-04).
- **3a** agents are still working → the sheet lists them and offers to leave them running (they keep their sessions, UXQ-2).

**Postconditions and record.** The note is captured in the project's knowledge with the date and the person's alias; it is shown at the next sitting in any app.

**Gate.** A drafted note is kept only after the person saves it.

**Without the app.** `sio-vault capture …` and `sio-vault context` at the start of a session.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-06 Act on a notification { #uc-nav-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-SHELL-06](shell.md#scr-shell-06) | — |

**Serves.** [F-NAV-4](../definition/features/navigation.md#f-nav-4-notifications) · **Satisfies.** F-NAV-4.AC1, F-NAV-4.AC2

**Goal.** When a gate arrives, an agent asks, a run fails or a suspect is raised, go straight to it.

**Preconditions.** _To write._

**Trigger.** A system notification arrives for one of the four events, from any app of the suite.

**Main success scenario.**

1. The person activates the notification; the owning app opens on the item (UC-NAV-11).

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-08 Decide chained gates in one sitting { #uc-nav-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | — | — | [SCR-SHELL-06](shell.md#scr-shell-06), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-NAV-02](#fl-nav-02) |

**Serves.** [F-NAV-1](../definition/features/navigation.md#f-nav-1-one-inbox-of-decisions-across-the-workspace) · **Satisfies.** F-NAV-1.AC5

**Goal.** When consecutive gates fall to the same person, decide them in one sitting while each still writes its own record.

**Preconditions.**

1. The person acts in a role (or all their roles) that owns several waiting gates; at least two of them are in order, such as the Define gate and the Design gate of one feature.

**Trigger.** The person opens a gate with Decide… (⌘↩) from the Inbox (UC-NAV-02).

**Main success scenario.**

1. The gate sheet shows step 1 of N and lists the following gates as numbered steps (DLG-GATE-01).
2. The person decides step 1 with its evidence in view.
3. The sheet moves to step 2 and shows its own evidence; step 2's evidence reflects the result of step 1.
4. The person decides each remaining step; at any step they may choose "Stop here"; the remaining gates stay in the Inbox.
5. The sheet closes after the last step and the inbox shows what remains.

**Alternatives and exceptions.**

- **3a** step 1 was sent back or rejected → later steps that depended on it are removed from the sheet and stay in the inbox as blocked.
- **3b** a later gate belongs to another person or another app → the chain ends before it, with a note naming who or what is next.
- **2a** the item changed since the sheet opened → the step shows "Changed meanwhile" and must be reviewed (PAT-9).

**Postconditions and record.** Each step is recorded as its own decision, with the person, the role and the evidence seen; chaining is a convenience only.

**Gate.** No step is decided together with another; one control, one decision (UXR-GEN-005).

**Without the app.** Each gate is its own `sio issues label <n> --set approved --actor human:<alias>`; chain order follows the stages.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-09 File an issue in any project { #uc-nav-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | issue-reviewer agent | — | [DLG-SHELL-05](shell.md#dlg-shell-05) | — |

**Serves.** [F-NAV-5](../definition/features/navigation.md#f-nav-5-file-an-issue-in-any-project) · **Satisfies.** F-NAV-5.AC1, F-NAV-5.AC2, F-NAV-5.AC3, F-NAV-5.AC4, F-NAV-5.AC5

**Goal.** File an issue of any type in any project, and let intake send it to where it belongs.

**Preconditions.**

1. A workspace with projects is open; the person may file in the target project.

**Trigger.** The person chooses File ▸ New Issue (⇧⌘N), or "File issue" on a selection, annotation or failure.

**Main success scenario.**

1. The New issue sheet opens with the project taken from the context (changeable), a type, a title and a description; a selection or annotation fills the quotation and the source reference (DLG-SHELL-05).
2. The person writes the title and description; the draft is kept as they type.
3. "Check where it belongs" runs intake: a need for new behaviour goes to Define, a defect to Implement, an unclear passage to the repository that owns it; the sheet shows the proposed project and type.
4. The person confirms or changes the target and chooses File.
5. The issue is filed; a banner names its ID chip and offers "Withdraw" for ten minutes.

**Alternatives and exceptions.**

- **4a** the target project cannot take the type (for example a defect in a definition tier) → the sheet names the allowed types and the proposed redirect.
- **4b** filing fails → the draft is kept and the problem names the failed command (DLG-CMN-04).
- **2a** the person quits → the draft is kept and reopens at the next launch.

**Postconditions and record.** An issue exists at the first label of its tier (`triage`); the filer is recorded; an issue-reviewer agent may take it from there.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio issues create …` (or `vio issues create …`; flags in `sio issues create --help`), with `--actor human:<alias>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-10 Read the post-run digest of an automatic flow { #uc-nav-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | agent | — | [SCR-SHELL-06](shell.md#scr-shell-06) | — |

**Serves.** [F-NAV-1](../definition/features/navigation.md#f-nav-1-one-inbox-of-decisions-across-the-workspace) · **Satisfies.** F-NAV-1.AC7

**Goal.** After an unattended run, see what ran, which checks passed and what waits in the queues.

**Preconditions.** _To write._

**Trigger.** The person opens the Inbox after an unattended run.

**Main success scenario.**

1. A digest at the top lists the sessions that ran, their results and the decisions now waiting (SCR-SHELL-06).

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-NAV-11 Move to another app of the suite on an item { #uc-nav-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-SHELL-06](shell.md#scr-shell-06), [SCR-SHELL-01](shell.md#scr-shell-01) | — |

**Serves.** [F-SHELL-3](../definition/features/shell.md#f-shell-3-app-switching-and-context) · **Satisfies.** F-SHELL-3.AC1, F-SHELL-3.AC2, F-SHELL-3.AC3

**Goal.** Continue work on an item in the app of the suite that owns that work, landing on the item with the same context.

**Preconditions.**

1. An item is in front of the person in one app; another app owns the work on it (a ready implementation issue belongs to BuildItOut, a design to MockItOut).

**Trigger.** The person chooses "Open in <App>" on a row, a chip's context menu, or Item ▸ Open in… (⌥⌘O).

**Main success scenario.**

1. The app builds a deep link with the workspace, project, ID and acting role (APP-7) and hands it to the system (PAT-8).
2. The owning app opens, or comes to the front, on the item; its window shows the same workspace and the same inbox (APP-6).
3. The previous app stays open at the place the person left; ⌘[ in the new app, or choosing the previous app in the Dock, returns there.

**Alternatives and exceptions.**

- **1a** the owning app is not installed → the item opens in this app, read-only, with the terminal command that does the work and a link to install the app.
- **2a** the app is open on another workspace → it opens a new window on this workspace.
- **1b** the item no longer exists or moved to another project → the target app says so and offers the project where the ID resolves (UC-NAV-03).

**Postconditions and record.** Nothing is recorded; the person's place in both apps is remembered.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** Open the project in a terminal and run the stage's skill from the plugin; deep links are `specitout://`, `builditout://`, `vibeitout://`, `mockitout://`, `architout://` with `open?project=…&id=…`.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-NAV-02 Work the inbox { #fl-nav-02 }

Use case [UC-NAV-02](#uc-nav-02), [UC-NAV-08](#uc-nav-08) · screens [SCR-SHELL-06](shell.md#scr-shell-06), [SCR-SHELL-04](shell.md#scr-shell-04), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Open the Inbox"])
  N2{"Does a decision wait on the acting role?"}
  N3["Select the oldest row; read its evidence"]
  N4{"Does this app own the decision?"}
  N5{"Is it a question an agent parked?"}
  N6["Answer in the agent's session"]:::agent
  N7[["Decide it"]]:::gate
  N8{"Is the owning app installed?"}
  N9["Open in the owning app"]
  N10["Read it here; copy the command that does the work"]
  N11{"Does another decision wait?"}
  N12(["Nothing waits on you"]):::done
  N1 --> N2
  N2 -- "yes" --> N3
  N2 -- "no" --> N12
  N3 --> N4
  N4 -- "yes" --> N5
  N4 -- "no" --> N8
  N5 -- "yes" --> N6
  N5 -- "no" --> N7
  N6 --> N11
  N7 --> N11
  N8 -- "yes" --> N9
  N8 -- "no" --> N10
  N9 --> N11
  N10 --> N11
  N11 -- "yes" --> N3
  N11 -- "no" --> N12
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The flow behind the inbox: each row is decided here, handed to its owning app, or read here when that app is not installed.

## Screens and dialogs



## UX requirements

### UXR-NAV-001 Inbox rows read in full { #uxr-nav-001 }

Inbox rows read in full.

| | Statement |
|---|---|
| C1 | Each inbox row MUST carry the kind of decision, the item's ID chip and title, the project, the age and the owning app, and MUST be read by VoiceOver as one sentence. |
| C2 | Rows MUST be grouped by project and ordered with the oldest waiting first. |
| V1 | Read a row with VoiceOver: "Approve, feature F-12, CallSheet definition, waiting two days, SpecItOut". |

### UXR-NAV-002 Quick open answers while typing { #uxr-nav-002 }

Quick open answers while typing.

| | Statement |
|---|---|
| C1 | Quick open MUST show first results within 300 ms of each keystroke on a workspace of ten thousand items, and MUST not block typing while a project is read. |
| V1 | Type into quick open on a large workspace; results update without lag. |
