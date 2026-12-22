# Prototypes

**App:** VibeItOut · **Stage:** Prototype · **Personas:** 

## Use cases

### UC-VIBE-01 Start a prototype { #uc-vibe-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [DLG-INIT-03](initialize.md#dlg-init-03), [SCR-VIBE-02](#scr-vibe-02) | — |

**Serves.** [F-VIBE-1](../definition/features/vibe.md#f-vibe-1-start-a-prototype-from-a-description) · **Satisfies.** F-VIBE-1.AC1, F-VIBE-1.AC2, F-VIBE-1.AC3, F-VIBE-1.AC4

**Goal.** Turn a name and a short description into an empty prototype that is ready for its first prompt, after seeing exactly what will be created.

**Preconditions.**

1. A workspace is open; the target folder is empty, or holds a clean Git repository to adopt, or does not exist yet.

**Trigger.** The person chooses New prototype… in VibeItOut's File menu, or in the sidebar of any app (⌥⇧⌘N).

**Main success scenario.**

1. The sheet asks for the prototype's name, its folder, a one-paragraph description and what is being built: app, library, command-line tool, service or other (DLG-INIT-03).
2. The sheet offers "Adopt the existing repository" when the folder holds a clean repository, and "Design tier: yes or no" for prototypes with no screens.
3. The person clicks Show plan; the sheet lists the repositories, branches and files that would be created: code on main, an orphan docs branch checked out beside the code folder, an orphan issues branch, the project manifest, CLAUDE.md and the plugin settings (DLG-INIT-03).
4. The person clicks Create; the app runs the command and shows its output as it runs (PAT-5).
5. The prototype joins the workspace and opens on the Prompt view with the description placed in the first prompt, not yet sent (SCR-VIBE-02).

**Alternatives and exceptions.**

- **1a** the folder already holds a SpecItOut or VibeItOut project → refused naming the project and its kind; nothing is written.
- **2a** the folder holds a repository with uncommitted changes → Adopt is disabled with "Commit or stash first".
- **4a** the command fails → the output stays visible with Retry; a partly created folder is named so the person can remove it.
- **1b** the vibeitout plugin is not installed or enabled for the folder's parent → the sheet says so and gives the settings change (APP-6).

**Postconditions and record.** A prototype project exists with `kind: prototype` in its manifest, an empty queue and a stopped run; the app records it in the workspace.

**Gate.** No gate; the dry-run plan and the Create button are the person's confirmation.

**Without the app.** `vio init --name ShotList-Prototype --layout prototype --dir ~/Projects/ShotList-Prototype --impl-kind app --description "…"` shows the plan; add `--apply` to create it; `--existing` adopts a clean repository; `--design no` omits the design tier.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-02 Prompt a change { #uc-vibe-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | chat session running the vibe-change skill | — | [SCR-VIBE-02](#scr-vibe-02), [SCR-SESS-01](sessions.md#scr-sess-01) | [FL-VIBE-01](#fl-vibe-01) |

**Serves.** [F-VIBE-2](../definition/features/vibe.md#f-vibe-2-change-a-prototype-by-prompting) · **Satisfies.** F-VIBE-2.AC1, F-VIBE-2.AC2, F-VIBE-2.AC3, F-VIBE-2.AC4, F-VIBE-2.AC5

**Goal.** Say what is wanted in plain words and have it defined, designed, specified and queued as ready issues, without any code being written by the conversation.

**Preconditions.**

1. A prototype is open and not frozen; the vibeitout plugin is enabled for it.

**Trigger.** The person opens the Prompt view (⌘1) and types in the chat session in the dock, or sends a prompt from another view (UC-VIBE-07).

**Main success scenario.**

1. The app checks that the prototype's folder is trusted by Claude before it types into the session; if not, the dock says "Claude is waiting for you to answer the folder trust prompt in the terminal" and holds the prompt (SCR-SESS-01).
2. The chat session runs the `vibe-change` skill: it classifies the prompt as feature, change, bug, refactor or question (SCR-VIBE-02).
3. For a feature or change, the session writes or amends the definition (a feature with criteria), the design when there is a user interface (use cases, screens, mockups), and the specification (requirements with test cases TC-n); each stays a draft until the session records it (SCR-VIBE-02).
4. The session files an issue per piece of work at `ready`, quoting the prompt verbatim and citing the requirements (SCR-VIBE-02).
5. The Prompt view lists, as ID chips, the items the prompt created or changed and the issues filed, with a link to each; the documents version has gone up by a minor release (SCR-VIBE-02).
6. The person reads the chips; clicking one opens the item in the as-built site (UC-VIBE-06), clicking an issue chip opens it in the Run view (UC-VIBE-04).
7. Filed issues are queued as planned if the person chose "Queue after each prompt" in the Prompt view; otherwise they wait at ready until the person adds them (SCR-VIBE-01).

**Alternatives and exceptions.**

- **2a** the prompt is a question → the session answers in the chat; no item is created and the chips list is empty.
- **2b** the prompt is too vague to specify → the session asks its question in the chat first; the person answers in the same session and nothing is written meanwhile.
- **3a** another session holds a draft of the same item (a `.draft` folder exists) → the Prompt view names the other session and the session waits; two writers never draft one item (PAT-2).
- **4a** a command fails → the session shows the failure in the dock and the Prompt view says which items were written before it; the person can ask the session to continue.
- T1 — the prototype is frozen → the Prompt view is read-only (UXR-VIBE-002).

**Postconditions and record.** Documents and ready issues exist, each issue quoting the prompt; commits carry the trailers `Issue:` and `Docs:` once built; the chat transcript stays in the session.

**Gate.** No gate; a prototype has no approvals (UXR-VIBE-003).

**Without the app.** In a Claude session in the prototype folder: describe the work; the `vibe-change` skill defines, designs, specifies and files issues (`vio issues list --label ready` lists them); `vio issues enqueue --action implement --plan <ids>` queues them.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-03 Plan from a document { #uc-vibe-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | prototype-planner agent | — | [SCR-VIBE-02](#scr-vibe-02), [SCR-VIBE-01](#scr-vibe-01) | — |

**Serves.** [F-VIBE-2](../definition/features/vibe.md#f-vibe-2-change-a-prototype-by-prompting) · **Satisfies.** F-VIBE-2.AC6

**Goal.** Turn a document the person already has into an ordered plan of ready issues grouped in milestones, and queue them.

**Preconditions.**

1. A prototype is open and not frozen; the person has a document (brief, notes, an exported message).

**Trigger.** The person drops the file on the Prompt view or chooses Plan from a document… in the Prompt view's menu.

**Main success scenario.**

1. The app shows the file name and asks for a title for the source and whether the plan is for the definition, design or both tiers (SCR-VIBE-02).
2. The chat session runs the `vibe-plan` skill; the source is taken in as a numbered source record ING-n (SCR-VIBE-02).
3. The prototype-planner agent writes the plan beside the source; the session turns it into definition, design and specification items as in UC-VIBE-02 (SCR-VIBE-02).
4. The session files the issues at `ready` with a milestone per step, such as "S1: Core list", and with dependencies between them (SCR-VIBE-02).
5. The Run view shows the issues as planned entries in plan order, grouped by milestone (SCR-VIBE-01).

**Alternatives and exceptions.**

- **2a** the file is not text the plugin can read → the app offers conversion and says which format; nothing is taken in.
- **4a** a dependency cycle is found → the session reports it in the chat and files nothing for the cycle until the person says which edge to drop.

**Postconditions and record.** A source record ING-n exists; the issues are planned entries with milestones and `depends-on` links.

**Gate.** No gate (UXR-VIBE-003).

**Without the app.** `vio source ingest --file brief.pdf --title "ShotList brief"` then, in the session, the `vibe-plan` skill; issues are made with `--milestone "S1: Core list" --depends-on 41 --label ready` and queued with `vio issues enqueue --action implement --plan <ids>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-04 Run the queue { #uc-vibe-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | prototype-implementer agent | — | [SCR-VIBE-01](#scr-vibe-01), [SCR-SESS-01](sessions.md#scr-sess-01) | — |

**Serves.** [F-VIBE-3](../definition/features/vibe.md#f-vibe-3-run-the-queue-with-health-in-the-loop) · **Satisfies.** F-VIBE-3.AC1, F-VIBE-3.AC2, F-VIBE-3.AC3, F-VIBE-3.AC4, F-VIBE-3.AC5

**Goal.** Build the queued issues one fresh agent at a time, and keep control: play, pause and stop, with the reason for anything that does not finish.

**Preconditions.**

1. A prototype is open and not frozen; at least one issue is planned or ready.

**Trigger.** The person opens the Run view (⌘2) and clicks Play (⌥⌘P).

**Main success scenario.**

1. The app starts the run: the state shows "playing" with the run id and the time (SCR-VIBE-01).
2. The app takes the next planned entry whose dependencies are done and hands it to a fresh prototype-implementer session that sees only that issue and the documents it cites; the entry shows in-progress, and the session appears in the dock as "Runner · #41" (SCR-VIBE-01, SCR-SESS-01).
3. The implementer writes the tests first, the code, and the document changes; it checks that tests pass and the documents check passes (SCR-SESS-01).
4. The implementer makes the linked commits; the entry shows done and the issue closed, and the run takes the next entry (SCR-VIBE-01).
5. The person clicks Pause (⌥⌘.); the state shows "pausing" until the current issue finishes, then "stopped" (SCR-VIBE-01).
6. The person clicks Stop; the state shows "stopped" and the current runner is ended; its issue shows interrupted until resumed or cancelled (SCR-VIBE-01).

**Alternatives and exceptions.**

- **2a** code health is red → feature entries show "held back: health red" and are not handed out; refactor entries still run; Play with "Continue anyway" lets features run (SCR-VIBE-01, UC-VIBE-08).
- **3a** the implementer cannot settle a question → it comments the question, labels the issue `needs-clarification`, finishes the entry as failed with the reason "clarification", and dependents show blocked; the Inbox gains a row (UC-VIBE-05).
- **3b** tests or the document check fail and cannot be fixed → the entry shows failed with the reason and the last command's output; a notification is sent; the run goes on to the next entry that does not depend on it.
- T1 — the app was quit or the machine slept during a run → on the next opening the state shows "interrupted"; nothing restarts; the banner offers Inspect worktrees, then Resume (`vio issues resume`) (PAT-9).
- T1 — the prototype is frozen → Play is not offered (UXR-VIBE-002).
- **2b** the runner session waits at a permission prompt → the dock tab turns amber and flashes; the person answers in the terminal; the app never sends keystrokes to a permission prompt.

**Postconditions and record.** Each finished issue is closed with commits carrying `Issue:`, `Docs:` and `Spec-Ref:` trailers and a patch release of the documents; the run state is kept in the project's run file.

**Gate.** The floors stand in for approval: tests pass, documents check clean with no drafts, commits made, a bug cites the requirement it violated (UXR-VIBE-003).

**Without the app.** `vio run play` (or `vio run play --allow-red`), then repeat `vio run next`; for each issue hand it to a fresh `prototype-implementer` agent (the `vibe-run` skill); `vio run pause`, `vio run stop`, `vio run status`; `vio issues resume` after an interruption.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-05 Answer a parked question { #uc-vibe-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [DLG-VIBE-01](#dlg-vibe-01), [SCR-SHELL-06](shell.md#scr-shell-06), [SCR-VIBE-01](#scr-vibe-01) | — |

**Serves.** [F-VIBE-4](../definition/features/vibe.md#f-vibe-4-answer-parked-questions) · **Satisfies.** F-VIBE-4.AC1, F-VIBE-4.AC2, F-VIBE-4.AC3, F-VIBE-4.AC4

**Goal.** Answer the question an agent parked so its issue rejoins the queue and the issues behind it are released.

**Preconditions.**

1. At least one issue has the label `needs-clarification` with a question comment.

**Trigger.** A row "Answer #44" in the Inbox (⇧⌘I), a badge on the Run view's failed entry, or a notification (SCR-SHELL-06).

**Main success scenario.**

1. The person opens the row; the answer sheet shows the issue title, the agent's question as it commented it, the options the agent offered, and the issues waiting behind it (DLG-VIBE-01).
2. The person picks an option or types an answer; they may open the cited documents from the sheet (DLG-VIBE-01).
3. The person clicks Answer and re-queue; the app records the answer as a comment under the person's identity (DLG-VIBE-01).
4. The issue's label moves to `feedback-provided` and then `ready`; the issue is queued again as planned; the issues blocked behind it return to waiting (SCR-VIBE-01).
5. The Inbox row leaves; if the run is playing, the entry is taken in its turn (SCR-VIBE-01).

**Alternatives and exceptions.**

- **2a** the answer changes what was defined (not just clarifies) → the sheet offers "Also prompt a change" which sends the answer to the chat session for UC-VIBE-02; the issue stays parked until the person confirms.
- **3a** someone answered it meanwhile → the sheet shows "Answered 2 min ago by ben" and offers Close (PAT-9).
- **1a** several questions wait → Next question moves through them in queue order.

**Postconditions and record.** A comment with the answer exists on the issue with the actor `human:<alias>`; the issue is `ready` with a planned entry.

**Gate.** No approval is involved; the answer is the person's decision on content only.

**Without the app.** `vio issues list --label needs-clarification`, `vio issues comments <id>`, then the `vibe-answer` skill: `vio issues comment <id> --body "…"`, labels to `feedback-provided` then `ready`, `vio issues enqueue --action implement --plan <id>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-06 Read the as-built site and what changed { #uc-vibe-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [SCR-VIBE-03](#scr-vibe-03), [SCR-DOC-01](docs.md#scr-doc-01) | — |

**Serves.** [F-VIBE-5](../definition/features/vibe.md#f-vibe-5-read-what-was-built-and-prompt-about-it) · **Satisfies.** F-VIBE-5.AC1, F-VIBE-5.AC2, F-VIBE-5.AC3

**Goal.** See what the prototype now says, and what is new since the last visit, without reading every page.

**Preconditions.**

1. A prototype is open; its documents have been built at least once.

**Trigger.** The person opens the Site view (⌘3), or clicks an ID chip anywhere.

**Main success scenario.**

1. The view shows the as-built site of the tier last used (definition, design, specification or implementation), rebuilt from the documents (SCR-VIBE-03).
2. Items changed since the person last looked carry a mark and the changed pages are listed in a strip "7 changed since 09:40" (SCR-VIBE-03).
3. The person clicks a mark; the page opens at the item, with the change shown against the version at the last look (SCR-VIBE-03).
4. The person clicks Compare versions… and picks two versions of a tier; the list of added, changed and retired items opens (SCR-VIBE-03).
5. The person clicks Mark all as seen; the last-look pointer moves to the current versions (SCR-VIBE-03).

**Alternatives and exceptions.**

- **1a** the site build fails → the view shows the last good build with a banner naming `vio-docs build` and Show log (PAT-5).
- **2a** nothing changed → "Nothing changed since 09:40" and the last three changes.

**Postconditions and record.** The last-look pointer is stored by the app per tier and per prototype; no document changes.

**Gate.** No gate.

**Without the app.** `vio-docs build`, open `site/`; `vio-docs changes <from> <to> --tier definition` lists the items changed between two versions.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-07 Prompt about an item or code element { #uc-vibe-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [DLG-VIBE-03](#dlg-vibe-03), [SCR-VIBE-03](#scr-vibe-03), [SCR-VIBE-02](#scr-vibe-02) | — |

**Serves.** [F-VIBE-5](../definition/features/vibe.md#f-vibe-5-read-what-was-built-and-prompt-about-it) · **Satisfies.** F-VIBE-5.AC4, F-VIBE-5.AC5

**Goal.** Start a prompt about the exact sentence, requirement or line of code being read, with the citation filled in.

**Preconditions.**

1. The person is reading a page in the site, or a source file in a code view; the prototype is not frozen.

**Trigger.** The person selects a block or a line and clicks Prompt about this (⌥⌘A), or uses the context menu (SCR-VIBE-03).

**Main success scenario.**

1. The sheet shows what is cited: an item and clause such as "R-SHOT-004 C2", or a file and line range such as "Sources/ShotList/ShotStore.swift:84-97", with the text quoted (DLG-VIBE-03).
2. The person types what they want, such as "show the scene number too"; they may add more citations (DLG-VIBE-03).
3. The person clicks Send to the chat session; the prompt, with the citations at its start, is typed into the session of the Prompt view; the app switches to that view (SCR-VIBE-02).
4. The session handles it as in UC-VIBE-02 (SCR-VIBE-02).

**Alternatives and exceptions.**

- **3a** the chat session is working on another prompt → the prompt waits in a list "Waiting to send" in the sheet's place and is sent when the session is idle.
- **1a** the line is in a generated or vendored file → the sheet warns and cites the owning document item if there is one.
- T1 — the prototype is frozen → the action is not offered (UXR-VIBE-002).

**Postconditions and record.** The prompt is recorded in the chat session; any resulting issue quotes it, citation included.

**Gate.** No gate; the sheet never edits the code (UXR-VIBE-001).

**Without the app.** Type into the Claude session: "About R-SHOT-004 C2: show the scene number too"; for code, "About Sources/ShotList/ShotStore.swift:84-97: …".

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-08 Check health and run an audit { #uc-vibe-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | vibe-audit auditors, code-auditor agent | — | [SCR-VIBE-04](#scr-vibe-04), [SCR-VIBE-01](#scr-vibe-01) | — |

**Serves.** [F-VIBE-3](../definition/features/vibe.md#f-vibe-3-run-the-queue-with-health-in-the-loop), [F-VIBE-6](../definition/features/vibe.md#f-vibe-6-audit-and-graduate) · **Satisfies.** F-VIBE-3.AC7, F-VIBE-6.AC1

**Goal.** Know whether the code is healthy and whether an audit is due, and run the audit when it is.

**Preconditions.**

1. A prototype is open; at least one issue has been completed or the person asks.

**Trigger.** The health chip in the Run view, or the Health view (⌘4).

**Main success scenario.**

1. The view shows overall status, code status (green, yellow or red), whether an audit is due and since how many issues, and the files changed most often (SCR-VIBE-04).
2. The person clicks Run tests; the view shows the result and updates the status (SCR-VIBE-04).
3. When an audit is due, a banner offers Run audit; the person confirms the audit issue's title (SCR-VIBE-04).
4. The app starts a chat-style audit session running the `vibe-audit` skill; the auditors correct the definition, design, specification and site, and the code-auditor files refactor issues, which are queued with high priority (SCR-VIBE-04, SCR-SESS-01).
5. When the audit is finished, the app marks it done; the health view shows "audit done, 0 since audit" (SCR-VIBE-04).

**Alternatives and exceptions.**

- **1a** code status is red → the banner says why and features are held back (UC-VIBE-04 X1); Run audit is offered with the refactor issues it would queue.
- **4a** a document correction fails the check → the audit session stays open for the person; the audit is not marked done.

**Postconditions and record.** One audit issue is closed; refactor issues exist at ready; the health record carries the new audit mark.

**Gate.** No gate.

**Without the app.** `vio health` (JSON: status, code_status, audit_due, since_audit, churn_hot), `vio health --run-tests`; the `vibe-audit` skill; then `vio health --mark-audit`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-09 Read the status in five lines { #uc-vibe-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [SCR-VIBE-01](#scr-vibe-01) | — |

**Serves.** [F-VIBE-3](../definition/features/vibe.md#f-vibe-3-run-the-queue-with-health-in-the-loop) · **Satisfies.** F-VIBE-3.AC6

**Goal.** Know in a glance what the prototype is doing and what changed, in five lines.

**Preconditions.**

1. A prototype is open.

**Trigger.** The strip at the top of the Run view, the menu-bar status, or the Inbox row for the prototype.

**Main success scenario.**

1. The strip shows five lines: run state and run id, queue counts (planned, waiting, in-progress, done, failed), code health, audit due, and documents changed since the last look (SCR-VIBE-01).
2. Each line is a link: the queue line goes to the entries, the health line to the Health view, the changes line to the Site view (SCR-VIBE-01).

**Alternatives and exceptions.**

- **1a** the prototype is frozen → the first line reads "frozen at proto-v0.7, graduated to CallSheet-Spec" and the rest are read-only.

**Postconditions and record.** Nothing is recorded.

**Gate.** No gate.

**Without the app.** The `vibe-status` skill runs `vio run status`, `vio health` and `vio-docs changes <from> <to> --tier definition` and reports in five lines.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-VIBE-10 Graduate a prototype { #uc-vibe-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PROTO | — | — | [DLG-VIBE-02](#dlg-vibe-02), [SCR-VIBE-04](#scr-vibe-04) | [FL-VIBE-02](#fl-vibe-02) |

**Serves.** [F-VIBE-6](../definition/features/vibe.md#f-vibe-6-audit-and-graduate) · **Satisfies.** F-VIBE-6.AC2, F-VIBE-6.AC3, F-VIBE-6.AC4, F-VIBE-6.AC5, F-VIBE-6.AC6

**Goal.** Move a proven prototype into new SpecItOut projects by the person's decision, leaving the prototype frozen and readable.

**Preconditions.**

1. A prototype is open and not frozen; the run is stopped or the person is ready to stop it.

**Trigger.** The person chooses Graduate… in the prototype's menu or in the Health view (SCR-VIBE-04).

**Main success scenario.**

1. The wizard runs the readiness check and lists each condition as passing or failing: clean worktrees, documents check, no suspects or drafts, acceptance criteria, design coverage, test cases, ledger complete, no open questions, health not red (DLG-VIBE-02).
2. For each failing condition the person fixes it (the wizard links to the Run, Site or Health view) or marks it a known gap with a sentence (DLG-VIBE-02).
3. The person types why they graduate; the app records it as the graduation decision (DLG-VIBE-02).
4. The wizard stops the run if it is playing, then asks for confirmation to freeze; freezing tags the code, documents and issues branches and records the health snapshot (DLG-VIBE-02).
5. The person chooses the names of the target projects, the layout (federated, consolidated or standalone), and for the implementation project its kind, language, platform and framework (DLG-VIBE-02).
6. The wizard shows the new repositories and files; the person clicks Graduate and confirms; the app creates the SpecItOut projects, enables the specitout plugin in each, records the reference to the prototype, and writes the prototype's documents as sources (DLG-VIBE-02).
7. The prototype now shows as frozen; the new projects open in SpecItOut, and the implementation project in BuildItOut when installed (APP-7).

**Alternatives and exceptions.**

- **1a** a condition fails and cannot be fixed → graduating is possible with known gaps recorded; the person's decision text names them.
- **4a** a worktree has uncommitted changes → freezing is refused until they are committed or discarded.
- **6a** a target folder exists → the wizard asks for another name; nothing is created.
- **6b** the command fails after freezing → the prototype stays frozen; the wizard offers Retry for the targets only.

**Postconditions and record.** A graduation decision source exists; tags `proto-v<def>`, `proto-v<def>-docs`, `proto-v<def>-issues`; new SpecItOut repositories with the `fast-track` preset; the prototype is read-only and is never converted.

**Gate.** The graduation decision is the person's own; no agent confirms it (UXR-VIBE-003).

**Without the app.** `vio source add --title "Graduation decision" --text "…"`; `vio graduate --check [--run-tests]`; `vio run stop`; `vio graduate --freeze --known-gap "…" --apply`; `vio graduate --to ShotList --name ShotList --layout federated --impl-kind app --lang swift --platform macos --apply`.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-VIBE-01 From a prompt to built code { #fl-vibe-01 }

Use case [UC-VIBE-02](#uc-vibe-02) · screens [SCR-VIBE-02](#scr-vibe-02), [SCR-SESS-01](sessions.md#scr-sess-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Prompt typed"])
  N2["Classify: feature, change, bug, refactor or question"]:::agent
  N3{"Clear enough to specify?"}
  N4["Define, then design when there is a UI, then specify with TC-n"]:::agent
  N5["Answer the question in the chat"]
  N6["File issues at ready quoting the prompt"]:::agent
  N7["Enqueue --plan"]
  N8["Play; run next"]
  N9["Fresh implementer takes the issue"]:::agent
  N10{"Tests pass, documents check, commits made?"}
  N11(["Issue closed; documents as built"]):::done
  N12{"Parked a question?"}
  N13["Answer the question"]
  N14["Comment, feedback-provided, ready, enqueue --plan"]
  N15(["Entry failed with its reason"]):::done
  N1 --> N2
  N2 --> N3
  N3 -- "yes" --> N4
  N3 -- "no" --> N5
  N4 --> N6
  N5 --> N2
  N6 --> N7
  N7 --> N8
  N8 --> N9
  N9 --> N10
  N10 -- "yes" --> N11
  N10 -- "no" --> N12
  N12 -- "yes" --> N13
  N12 -- "no" --> N15
  N13 --> N14
  N14 --> N8
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** A prompt becomes documents and ready issues; the queue builds them one fresh agent at a time; a parked question loops back.

### FL-VIBE-02 Graduation { #fl-vibe-02 }

Use case [UC-VIBE-10](#uc-vibe-10) · screens [DLG-VIBE-02](#dlg-vibe-02), [SCR-VIBE-04](#scr-vibe-04)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Graduate…"])
  N2["vio graduate --check"]
  N3{"Gaps?"}
  N4["Fix, or record known gaps"]
  N5[["Person records the graduation decision"]]:::gate
  N6["vio run stop"]
  N7["vio graduate --freeze --apply"]
  N8["vio graduate --to … --apply: init SpecItOut projects"]
  N9(["Prototype frozen; the new projects open in SpecItOut and BuildItOut"]):::done
  N1 --> N2
  N2 --> N3
  N3 -- "yes" --> N4
  N3 -- "no" --> N5
  N4 --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N8
  N8 --> N9
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** Check, record gaps, decide, stop, freeze, create the projects.

## Screens and dialogs

### DLG-VIBE-01 Answer a parked question { #dlg-vibe-01 }

**Kind:** Sheet · **Use cases:** [UC-VIBE-05](#uc-vibe-05) · **Status:** draft

**Purpose.** The sheet where a parked question is answered and its issue queued again.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Answer a parked question", id: "DLG-VIBE-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer #44").font(.title3); IDChip(id: "#44"); Pill(text: "needs-clarification", tint: "#f08c00") }
  Text("Filter by crew member").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Text("Question from the implementer, 14:51").font(.caption).foregroundStyle(.secondary)
    Text("R-SHOT-009 says \"filter by crew\" but the model has no crew field. Should I add a crew list to each shot, or filter on the department name?")
  }
  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.id("E2").callout(2, alignment: .topTrailing)
  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").id("E3").callout(3, alignment: .topTrailing)
  Text("Waiting behind it: #45 Crew call list").font(.caption).foregroundStyle(.secondary)
  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
}
.padding(16).frame(width: 520)
```

**States.**

- state answered meanwhile: someone answered → "Answered 2 min ago by ben"; Close only (PAT-9)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Question | the agent's comment on the issue | read-only; links to the cited documents |
| Options | the options the agent offered | one choice; none is preselected when the agent had no preference |
| Detail | free text | added to the answer |
| Answer and re-queue | records the comment, sets feedback-provided then ready and queues the issue again | disabled until an option or text is given |

</div>

**Entry and exit.**

- entry: the Inbox row "Answer #44", a failed entry in the Run view, or a notification
- ⌘↩ answers; Esc closes

### DLG-VIBE-02 Graduate wizard { #dlg-vibe-02 }

**Kind:** Sheet · **Use cases:** [UC-VIBE-10](#uc-vibe-10) · **Status:** draft

**Purpose.** The graduation wizard: check, known gaps, freeze, targets and the final confirmation.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Graduate wizard", id: "DLG-VIBE-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Graduate ShotList-Prototype").font(.title3); Spacer(); Text("Step 1 of 5 · Check").font(.caption).foregroundStyle(.secondary) }
  VStack(alignment: .leading, spacing: 3) {
    Label("Worktrees clean", systemImage: "checkmark.circle.fill")
    Label("Documents check passes, no drafts or suspects", systemImage: "checkmark.circle.fill")
    Label("Acceptance criteria and test cases present", systemImage: "checkmark.circle.fill")
    Label("Design coverage: 2 screens have no mockup", systemImage: "exclamationmark.triangle.fill")
    Label("No open questions", systemImage: "checkmark.circle.fill")
    Label("Health is yellow, not red", systemImage: "checkmark.circle.fill")
  }
  .id("E1").callout(1, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Text("Known gaps").font(.headline)
    TextField("Gap", text: "Two screens have no mockup; the export screen is drawn in the next project.")
    Button("Add gap", systemImage: "plus")
  }
  .id("E2").callout(2, alignment: .topTrailing)
  Text("Freezing stops the run, tags main, docs and issues as proto-v0.9.0, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
  Form {
    TextField("Layout", text: "federated")
    TextField("Projects", text: "ShotList (definition), ShotList-Design, ShotList-Spec, ShotList-macOS")
  }
  .id("E4").callout(4, alignment: .topTrailing)
  Text("The prototype stays frozen and is never converted.").font(.caption)
  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16).frame(width: 560)
```

**States.**

- state step 2: decision → the person's reason is required before Freeze
- state failed after freeze: the new projects were not created → the prototype stays frozen; Retry targets only

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Check results | each readiness condition as passing or failing with the reason | a failing row links to the view that fixes it |
| Known gaps | text per gap the person accepts | Add gap records it; gaps are kept in the decision |
| Freeze notice | what freezing does | read-only; stops the run first |
| Targets | layout, project names and implementation kind | federated, consolidated or standalone |
| Graduate | the final confirmation | records the decision, freezes, creates the SpecItOut projects |

</div>

**Entry and exit.**

- entry: Graduate… in the Health view or the prototype menu
- Back and Cancel are available until Graduate; after it, only Close

### DLG-VIBE-03 Prompt about this { #dlg-vibe-03 }

**Kind:** Sheet · **Use cases:** [UC-VIBE-07](#uc-vibe-07) · **Status:** draft

**Purpose.** The sheet that turns a cited item or code line into a prompt for the chat session.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt about this", id: "DLG-VIBE-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Prompt about this").font(.title3)
  VStack(alignment: .leading, spacing: 4) {
    HStack { IDChip(id: "R-SHOT-004"); Text("C2").font(.caption) }
    Text("A drag handle on each row reorders shots inside a scene.").font(.callout)
  }
  .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
  Text("or, for code: Sources/ShotList/ShotStore.swift:84-97").font(.caption).foregroundStyle(.secondary)
  TextField("What do you want?", text: "Show the scene number on the handle too.").frame(height: 70).id("E2").callout(2, alignment: .topTrailing)
  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top) }
}
.padding(16).frame(width: 480)
```

**States.**

- state session busy: the chat session is handling another prompt → the prompt waits and is sent when it is idle

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Citation | the selected item and clause, or file and line range, with its text | read-only; Add another citation adds more |
| Prompt text | free text | required |
| Send to the chat session | types the citations and the text into the prototype's chat session | switches to the Prompt view |

</div>

**Entry and exit.**

- entry: Prompt about this on a block or code line (⌥⌘A)
- ⌘↩ sends; Esc closes

### SCR-VIBE-01 Prototype window: Run view { #scr-vibe-01 }

**Kind:** Window · **Use cases:** [UC-INIT-08](initialize.md#uc-init-08), [UC-VIBE-03](#uc-vibe-03), [UC-VIBE-04](#uc-vibe-04), [UC-VIBE-05](#uc-vibe-05), [UC-VIBE-08](#uc-vibe-08), [UC-VIBE-09](#uc-vibe-09) · **Status:** draft

**Purpose.** The Run view: the queue, the run controls, the health chip and the runner's session in the dock.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prototype window: Run view", id: "SCR-VIBE-01", device: .desktop, chrome: "macos")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Run", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Run").font(.title2)
      Pill(text: "playing", tint: "#2f9e44")
      Text("run r7 · since 14:02").font(.caption).foregroundStyle(.secondary)
      Spacer()
      HStack(spacing: 6) {
        Button("Play", systemImage: "play.fill")
        Button("Pause", systemImage: "pause.fill")
        Button("Stop", systemImage: "stop.fill")
      }.id("E2").callout(2, alignment: .topTrailing)
      Pill(text: "code: yellow", tint: "#f08c00").id("E3").callout(3, alignment: .topTrailing)
    }
    List {
      Row("#41 Shot list sorted by scene", subtitle: "S1: Core list · implementer working", detail: "in-progress").selected()
      Row("#42 Add a shot with a drag handle", subtitle: "S1: Core list · waits for #41", detail: "waiting")
      Row("#43 Export to CSV", subtitle: "S2: Export · planned", detail: "planned")
      Row("#40 Empty state for a new list", subtitle: "S1: Core list · finished 13:48", detail: "done")
      Row("#44 Filter by crew member", subtitle: "S2: Export · needs an answer", detail: "failed")
    }
    .id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Held back while code health is red").font(.headline)
      Text("None now. Features wait here with the reason when code health turns red; refactor issues still run.").font(.caption).foregroundStyle(.secondary)
    }
    .padding(8).border(.separator).cornerRadius(6).id("E4").callout(4, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#41 in progress").font(.headline)
    IDChip(id: "#41")
    Text("Runner: prototype-implementer, fresh session").font(.caption)
    Text("Floors: tests · docs check · commit trailers").font(.caption).foregroundStyle(.secondary)
    Button("Open the runner").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 280).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Chat", "Runner · #41", "Terminal"], lines: ["⏺ vio run next  → #41 handed to a fresh prototype-implementer", "⏺ swift test --filter ShotListTests", "  ✓ 9 passed", "⏺ vio commit 41 --summary \"Sort shots by scene\""])
}
```

**States.**

- state stopped: no run → "Stopped"; Play offered; the queue shows planned entries
- state interrupted: the app or machine stopped during a run → banner "Interrupted at 14:31" with Inspect worktrees, then Resume (PAT-9)
- state frozen: graduated → "Frozen at proto-v0.9.0"; no controls; the queue is read-only (UXR-VIBE-002)
- state empty: no entries → "Nothing queued" with Prompt a change
- state failed: an entry failed → row in red with the reason; the Inbox gains a row if the reason is clarification

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Queue | entries with issue, title, milestone and state (planned, waiting, in-progress, done, failed) | in plan order; failed rows show their reason; selecting a row shows it in the inspector |
| Run controls | run state stopped, playing, pausing or interrupted, with run id and start time | Play (⌥⌘P), Pause, Stop; Play is disabled when frozen or when nothing is planned |
| Health chip | code status from the health check: green, yellow or red | click opens the Health view (⌘4); red holds features back |
| Held back | planned feature entries held by health, with the reason | refactor entries still run; Continue anyway restarts Play with red allowed |
| Runner inspector | the selected entry's issue, its runner session and the floors | Open the runner opens its tab in the dock |

</div>

**Entry and exit.**

- entry: ⌘2, the prototype in the sidebar, or the deep link `vibeitout://open?project=…&id=#41` (APP-7)
- Play runs the next planned entry in a fresh runner session; the dock gains the tab "Runner · #41" (SCR-SESS-01)
- A five-line status strip shows state, queue, health, audit and changes; each line links to the queue, Health or Site (UC-VIBE-09)

### SCR-VIBE-02 Prompt view { #scr-vibe-02 }

**Kind:** View · **Use cases:** [UC-VIBE-01](#uc-vibe-01), [UC-VIBE-02](#uc-vibe-02), [UC-VIBE-03](#uc-vibe-03), [UC-VIBE-07](#uc-vibe-07) · **Status:** draft

**Purpose.** The Prompt view: the chat session in an enlarged dock, with the items each prompt changed.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt view", id: "SCR-VIBE-02", device: .desktop, chrome: "macos")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Prompt", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Prompt").font(.title2); Spacer(); Button("Plan from a document…", systemImage: "doc.badge.plus"); Checkbox("Queue after each prompt") }
    VStack(alignment: .leading, spacing: 4) {
      Text("Last prompt · 14:20").font(.caption).foregroundStyle(.secondary)
      Text("Let me sort the shot list by scene and add a drag handle to re-order shots.")
      Text("Classified: feature · documents 0.8.0 → 0.9.0").font(.caption).foregroundStyle(.secondary)
    }
    .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 6) {
      Text("Created or changed by this prompt").font(.headline)
      HStack(spacing: 6) { IDChip(id: "F-3"); IDChip(id: "UC-LIST-02"); IDChip(id: "SCR-LIST-01"); IDChip(id: "R-SHOT-004"); IDChip(id: "TC-12") }
      Text("Issues filed at ready").font(.caption).foregroundStyle(.secondary)
      HStack(spacing: 6) { IDChip(id: "#41"); IDChip(id: "#42") }
    }
    .padding(8).id("E2").callout(2, alignment: .topTrailing)
    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Selected").font(.headline)
    IDChip(id: "#41")
    Text("Sort shots by scene").font(.callout)
    Text("Quotes the prompt, cites R-SHOT-004").font(.caption).foregroundStyle(.secondary)
    Button("Open in Run").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 260).id("E4").callout(4, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["> Let me sort the shot list by scene and add a drag handle to re-order shots.", "⏺ classify: feature", "⏺ define F-3 · design UC-LIST-02, SCR-LIST-01 · specify R-SHOT-004 (TC-12)", "⏺ vio issues create … --label ready  → #41, #42", "Ask anything about the prototype, or describe a change…"])
}
```

**States.**

- state empty: new prototype → the description is placed in the dock's prompt line, not sent
- state waiting for trust: the folder is not trusted by Claude → "Claude is waiting for you to answer the folder trust prompt in the terminal"; the prompt is held (SCR-SESS-01)
- state working: the session is handling a prompt → the dock tab shows working; E2 shows items as they are recorded
- state frozen: graduated → the view is read-only and the prompt line is hidden (UXR-VIBE-002)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Last prompt | the prompt, its classification and the documents version before and after | read-only; Show full transcript opens the dock tab |
| Created or changed | ID chips of the items the prompt wrote, and the issues filed at ready | each chip opens its item in the Site view; an issue chip opens it in the Run view |
| No-code note | whether any source file changed | always "No code was changed" while a prompt is handled; there is no edit-code action in this view (UXR-VIBE-001) |
| Selected item | the chip chosen in E2, its title and what it cites | Open in Run or Open in Site |

</div>

**Entry and exit.**

- entry: ⌘1; a prompt sent from Prompt about this (DLG-VIBE-03) arrives with its citation
- Plan from a document… opens a file chooser and starts the plan (UC-VIBE-03)
- "Queue after each prompt" queues the filed issues as planned when the prompt is done

### SCR-VIBE-03 As-built site with changes { #scr-vibe-03 }

**Kind:** View · **Use cases:** [UC-VIBE-06](#uc-vibe-06), [UC-VIBE-07](#uc-vibe-07) · **Status:** draft

**Purpose.** The as-built site with changed-since-last-look marks and Prompt about this on any block.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "As-built site with changes", id: "SCR-VIBE-03", device: .desktop, chrome: "macos")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Site", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Picker("Tier", selection: "Specification") { Text("Definition"); Text("Design"); Text("Specification"); Text("Implementation") }.pickerStyle(.segmented)
      Spacer()
      Pill(text: "7 changed since 09:40", tint: "#e8590c").id("E2").callout(2, alignment: .topTrailing)
      Button("Compare versions…", systemImage: "arrow.triangle.2.circlepath")
      Button("Mark all as seen")
    }
    VStack(alignment: .leading, spacing: 8) {
      Text("R-SHOT-004 Sort shots by scene").font(.title3)
      HStack(spacing: 6) { Pill(text: "changed", tint: "#e8590c"); Text("0.8.0 → 0.9.0").font(.caption).foregroundStyle(.secondary) }
      Text("C1: The list is sorted by scene number, then by shot number.")
      Text("C2: A drag handle on each row reorders shots inside a scene.").background("#fff3bf")
      HStack { Button("Prompt about this", systemImage: "bubble.left").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top); Text("⌥⌘A").font(.caption).foregroundStyle(.secondary) }
      Text("TC-12 Reordering keeps scene numbers unchanged.").font(.callout)
    }
    .padding(12).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changed since last look").font(.headline)
    Row("R-SHOT-004", subtitle: "changed · C2 added")
    Row("UC-LIST-02", subtitle: "new")
    Row("SCR-LIST-01", subtitle: "changed · E4 added")
  }
  .padding(10).frame(width: 260).id("E4").callout(4, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change"], lines: ["Waiting for a prompt."])
}
```

**States.**

- state build failed: `vio-docs build` failed → last good build with a banner and Show log (PAT-5)
- state nothing changed: no changes → "Nothing changed since 09:40" and the last three changes
- state frozen: graduated → read-only; Prompt about this is not offered (UXR-VIBE-002)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Site page | the built page of the chosen tier at the current version | scrolls; blocks and clauses are selectable; changed blocks are highlighted |
| Changed strip | count and time of the last look | click lists the changed items; Mark all as seen moves the pointer |
| Prompt about this | the selected item, clause or code line | opens the sheet (DLG-VIBE-03); also ⌥⌘A and the context menu |
| Changed list | items changed since the last look with the kind of change | click scrolls to the item with the change against the old version |

</div>

**Entry and exit.**

- entry: ⌘3, or an ID chip anywhere
- Compare versions… picks two versions of a tier and lists the items added, changed and retired
- Source files open in a code view with the same Prompt about this action; the code view has no edit action (UXR-VIBE-001)

### SCR-VIBE-04 Health and audit { #scr-vibe-04 }

**Kind:** View · **Use cases:** [UC-VIBE-08](#uc-vibe-08), [UC-VIBE-10](#uc-vibe-10) · **Status:** draft

**Purpose.** Health, code status, audit due and churn hot spots, with Run audit.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Health and audit", id: "SCR-VIBE-04", device: .desktop, chrome: "macos")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Health", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 10) {
    Text("Health").font(.title2)
    HStack(spacing: 12) {
      VStack(alignment: .leading) { Text("Status").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Code").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Audit").font(.caption); Pill(text: "due · 11 since audit", tint: "#e03131") }
      Spacer()
      Button("Run tests", systemImage: "checkmark.seal")
    }
    .id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Files changed most often").font(.headline)
      List {
        Row("Sources/ShotList/ShotStore.swift", subtitle: "9 of the last 11 issues")
        Row("Sources/ShotList/ListView.swift", subtitle: "6 of the last 11 issues")
      }
    }
    .id("E2").callout(2, alignment: .topTrailing)
    HStack(spacing: 8) {
      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top)
      Text("Files an audit issue, corrects documents, queues refactors.").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Graduate…", systemImage: "flag")
    }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Advice").font(.headline)
    Text("Code is yellow: two files change in most issues. An audit is due; refactor issues will be queued at high priority.").font(.caption)
  }
  .padding(10).frame(width: 260).id("E4").callout(4, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Audit"], lines: ["⏺ vio health", "  status: yellow · code_status: yellow · audit_due: true · since_audit: 11"])
}
```

**States.**

- state red: code status red → banner "Features are held back" with Continue anyway and the refactor issues that would clear it
- state frozen: graduated → the health snapshot taken at freezing, read-only

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Status | overall status, code status and audit due with the count since the last audit | read-only; Run tests updates it |
| Hot spots | files changed in most recent issues | click opens the file in a code view; no edit action |
| Run audit | the audit that would run and the refactors it would queue | starts the audit session; disabled while the run is playing a feature |
| Advice | the health check's advice | read-only |

</div>

**Entry and exit.**

- entry: ⌘4, or the health chip in the Run view
- Graduate… opens the wizard (DLG-VIBE-02)

## UX requirements

### UXR-VIBE-001 The chat session never writes code { #uxr-vibe-001 }

Prompting changes the documents and the queue, not the code.

| | Statement |
|---|---|
| C1 | The Prompt view MUST NOT offer any action that edits source code; every code change MUST be a queued issue run by a fresh agent. |
| C2 | Code views MUST show code read-only; the only action on a line is Prompt about this. |
| V1 | Inspect the Prompt, Site and Health views and the code view: no control writes a file outside the documents and the queue. |

### UXR-VIBE-002 A frozen prototype is read-only { #uxr-vibe-002 }

Graduation leaves the prototype as a record.

| | Statement |
|---|---|
| C1 | A frozen prototype MUST open read-only: Play, prompts, answers and graduation MUST NOT be offered. |
| C2 | The window MUST show "Frozen at proto-v<version>" and where it graduated to. |
| V1 | Freeze a prototype; check every view offers no write action. |

### UXR-VIBE-003 Nothing in VibeItOut asks for an approval { #uxr-vibe-003 }

Prototypes have no approval gates.

| | Statement |
|---|---|
| C1 | VibeItOut MUST NOT show an approval gate, an Approve button or an approvals count; the run's floors stand in for approval. |
| C2 | The only decision of the person is the answer to a parked question and the graduation decision. |
| V1 | Walk every view and sheet; none offers Approve. |
