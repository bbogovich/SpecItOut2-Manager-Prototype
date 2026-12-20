# Five apps over one core

The lifecycle is split across five focused apps that share one core library, one UI kit and one workspace
(UXD-1). Each app owns the stages and gates of one kind of work; every app shows the same workspace, the
same inbox and the same running agents, so nobody loses context by switching apps.

## Suite features

The definition states what the split must achieve: five focused apps (F-SUITE-1), one workspace and inbox
(F-SUITE-2), agents visible from every app (F-SUITE-3), moving between apps without losing place
(F-SUITE-4), no process state in the apps (F-SUITE-5) and Windows and Linux equivalents on a shared core
(F-SUITE-6).

## The apps and their windows

### APP-1 SpecItOut window { #app-1 }

SpecItOut is the hub of the suite (UXD-2): it is where a workspace is set up and where the Product Owner and the Spec Maintainer work. Its sidebar lists every project of the workspace, including those whose stages belong to other apps.

| | Statement |
|---|---|
| W1 | One main window per workspace; several may be open (⌃⌘N, or Open in New Window on a project), each with its own view, project and acting role (SRC-2#UXD-24). |
| W2 | Separate windows: Welcome and setup checklist (SCR-SET-01), Workspace manager (SCR-SET-02), Settings (SCR-SET-03, shared by every app of the suite). |
| V1 | Define (⌘1) — feature board, feature detail, change requests, ingest, personas, roadmap (SCR-DEF-01, SCR-DEF-02). |
| V2 | Specify (⌘2) — the specification document with annotations, incoming batches, change sets (SCR-SPEC-01, SCR-SPEC-02, SCR-SPEC-03). |
| V3 | Release (⌘3) — acceptance items, release candidate, readiness, notes, go or no-go (SCR-DEL-01, SCR-DEF-07). |
| V4 | Trace (⌘4) — forward and backward trace, gaps and suspects, change log (SCR-TRC-01, SCR-TRC-02). |
| V5 | Library, in the sidebar rather than the view picker — Docs (SCR-DOC-01), Vault (SCR-KNW-01), Reports (SCR-CST-01). |
| V6 | Inbox and Activity, at the top of the sidebar; the Inbox is the home view (SCR-SHELL-06). |
| V7 | navigation — The view picker shows only the views the selected project's kind supports: a definition shows Define and Trace; a specification Specify and Trace; a product (several tiers) all four; a prototype shows none and offers Open in VibeItOut (APP-7). |
| V8 | navigation — Selecting an implementation project shows its trace and documentation here and offers Open in BuildItOut for its queue. |
| R1 | Product Owner → Define; Spec Maintainer → Specify; Workspace owner → Inbox; Solo developer → Inbox. |

### APP-2 BuildItOut window { #app-2 }

Outline. BuildItOut is the developer's and tester's app for SpecItOut implementation projects. Its full design belongs in its own repository; this item fixes its place in the suite.

| | Statement |
|---|---|
| W1 | One main window per workspace, opened on a SpecItOut implementation project; several allowed, as in SpecItOut. |
| V1 | Queue (⌘1) — work items with their issues in dependency order, the queue and what to do next (SCR-IMPL-01, SCR-IMPL-02). |
| V2 | Sessions (⌘2) — every agent session of the workspace (SCR-SESS-02); the agent dock shows the selected one. |
| V3 | Review (⌘3) — review items and the change map, the knowledge pack, the diff (SCR-REV-01). |
| V4 | Verify (⌘4) — verification items and item runs (SCR-TEST-02). |
| V5 | Bugs (⌘5) — triage and diagnosis (SCR-COR-01). |
| V6 | Ledger (⌘6) — requirements status, handoffs and reconciliation, forge sync (stubs in this outline). |
| V7 | navigation — A definition, design or specification project selected in the sidebar offers Open in SpecItOut (or MockItOut, ArchItOut); a prototype offers Open in VibeItOut. |
| R1 | Developer → Queue; Reviewer → Review; QA Tester → Verify. |

### APP-3 VibeItOut window { #app-3 }

Outline. VibeItOut is the prototyper's app; it has no gates, so it has no Acting as menu of its own beyond the workspace's (UXR-VIBE-003).

| | Statement |
|---|---|
| W1 | One window per prototype (a prototype is one repository with its docs worktree and issues branch); several prototypes may be open at once. |
| V1 | Prompt (⌘1) — the chat session running vibe-change, with what the last prompt created and the issues it filed (SCR-VIBE-02). |
| V2 | Run (⌘2) — the queue with run controls, the runner session, health (SCR-VIBE-01). |
| V3 | Site (⌘3) — the as-built documentation with changes since last look and Prompt about this (SCR-VIBE-03). |
| V4 | Health (⌘4) — health, audits and graduation (SCR-VIBE-04, DLG-VIBE-02). |
| V5 | navigation — A frozen (graduated) prototype opens read-only on Site, with links to the SpecItOut projects it graduated into. |
| V6 | navigation — The sidebar shows the workspace like every app (APP-6); SpecItOut projects offer Open in SpecItOut or BuildItOut. |
| R1 | Prototyper → Run when the run is playing, Prompt otherwise. |

### APP-4 MockItOut window { #app-4 }

Outline. MockItOut is the designer's app; its full design is in the MockItOut repository.

| | Statement |
|---|---|
| W1 | One main window per workspace, opened on a design tier (or a product with one). |
| V1 | Features (⌘1) — the feature design workspace: a feature's criteria, use cases, existing designs and pending design issues (SCR-DES-01). |
| V2 | Canvas (⌘2) — a screen's mockitdown file as canvas, prompt or source; every edit is a draft. |
| V3 | Compare (⌘3) — current and proposed side by side, overlaid or as a diff (SCR-DES-02). |
| V4 | Components (⌘4) — shared components and their consumers. |
| R1 | UX Designer → Features. |

### APP-5 ArchItOut window { #app-5 }

Outline. ArchItOut is the architect's app; its full design is in the ArchItOut repository.

| | Statement |
|---|---|
| W1 | One main window per workspace, opened on a specification (ArchItOut's documents are specification folders). |
| V1 | Queue (⌘1) — designs awaiting a verdict, features for an optional evaluation, architect reviews, spec-ready (SCR-ARC-01). |
| V2 | Review (⌘2) — the architect review of one feature: impact, integrity checks, mapping of requirements (SCR-ARC-04). |
| V3 | Architecture (⌘3) — A-, M- and ADR- items as diagrams and drafts. |
| V4 | Watch (⌘4) — what changed upstream and in the specifications since the last look. |
| R1 | Architect → Queue. |

### APP-6 Parts every window shares { #app-6 }

The shared UI kit draws these parts the same way in every app, so moving between apps never means relearning the window.

| | Statement |
|---|---|
| W1 | Sidebar (SCR-SHELL-02): Inbox and Activity; the workspace's products with their tiers; prototypes; Agents (every running session, with its state dot); Library (Docs, Vault, Reports — in apps other than SpecItOut these open SpecItOut or a read-only view). |
| W2 | Toolbar: the app's name and the context pop-up (workspace ▸ project), the view picker, Acting as (hidden with one role), search (⌘K) and the inspector toggle. |
| W3 | Inspector (⌥⌘I, SCR-SHELL-04): the selected item's trace, decisions with acting role and date, evidence and cost. |
| W4 | Agent dock (⌃`, SCR-SESS-01): along the bottom, hidden until a session exists; one tab per session. |
| W5 | Sheets for every form and every gate (DLG-GATE-01); one sheet at a time. |
| V1 | navigation — Inbox (⇧⌘I) is the home view of every app; it lists the decisions of all apps and names the owner of each (UXD-4). |
| V2 | navigation — Quick open (⌘K, DLG-SHELL-01) finds any ID, title, page or command across the workspace; an item owned by another app opens there (APP-7). |
| V3 | navigation — Back and forward (⌘[ and ⌘]) cross app boundaries: returning from a sibling app is Back. |
| V4 | navigation — Each window remembers its view, selection, inspector and dock per workspace and project. |
| W6 | Keyboard, the same in every app: ⌘1…⌘8 views · ⇧⌘I Inbox · ⌘K quick open · ⌥⌘I inspector · ⌃` agent dock (⌃⌘1…⌃⌘9 its tabs) · ⌥⌘G Agents · ⌥⌘R Acting as · ⌥⌘K workspace and project · ⌥⌘O Open in the owning app · ⌘[ and ⌘] back and forward · ⌘R re-read · ⇧⌘N new issue · ⌃⌘N new window · ⌥⌘N new workspace · ⌥⇧⌘N new prototype · ⇧⌘R start an agent on the selection · ⇧⌘A annotate · ⌥⌘T trace · ⌘D diff · ⇧⌘V vault · ⇧⌘E end sitting · ⌘, settings. |
| W7 | In sheets: ⌘↩ the primary action (Approve in a gate) · ⌥⌘↩ Request changes · ⌘⌫ Reject · Esc cancel. ⌘N in a view creates that view's item (a feature in Define). VibeItOut adds ⌥⌘P Play, ⌥⌘. Pause and ⌥⌘A Prompt about this. |

### APP-7 Deep links and hand-offs between apps { #app-7 }

The hand-off model of the MockItOut and ArchItOut proposals, extended to the whole suite.

| | Statement |
|---|---|
| V1 | navigation — Every app answers its own URL scheme: specitout://, builditout://, vibeitout://, mockitout://, architout://, each with open?workspace=…&project=…&id=… (an ID, a qualified citation, an issue #n or a page). |
| V2 | navigation — An app opened by a link brings the window of that workspace forward, selects the project and shows the item; the opening app records itself so Back returns to it (PAT-8). |
| V3 | navigation — When the owning app is not installed, the link opens in SpecItOut in a read-only view of the item with the command that does the work (W clause of its use case) and a link to install the app. |
| V4 | navigation — Links in issues, comments and documents that name an ID open in the owning app; ⌘-click opens the item's trace instead (PAT-4). |
| V5 | navigation — Every chip offers Copy link, which copies the item's deep link for use in a forge comment or a chat. |

### APP-8 Role defaults { #app-8 }

Which app and view a role starts in, and what its inbox shows. The solo developer holds several roles and switches with Acting as; the inbox then follows the role.

| | Statement |
|---|---|
| R1 | The roles a person holds come from the project (sdd.json roles, matched by the person's alias); Acting as lists only those roles and is hidden when there is one. |
| R2 | Product Owner — SpecItOut, Define; inbox: features and change requests to approve, designs to approve, acceptance, release. |
| R3 | UX Designer — MockItOut, Features; inbox: design issues, suspect designs, reviewer reports. |
| R4 | Architect — ArchItOut, Queue; inbox: verdicts, architect reviews, specification change sets, spec-ready, code reviews to waive. |
| R5 | Spec Maintainer — SpecItOut, Specify; inbox: incoming requirements, clarifications, change sets to prepare. |
| R6 | Developer — BuildItOut, Queue; inbox: dry runs, batches, questions from agents, code reviews (as Reviewer), bugs, verified issues to sign off. |
| R7 | QA Tester — BuildItOut, Verify; inbox: verification items ready to run. |
| R8 | Prototyper — VibeItOut, Run; inbox: parked questions, failed runs, audits due. |
| R9 | Workspace owner — SpecItOut, Inbox; inbox: setup problems, plugin mismatches, sync conflicts. |

## Suite rules


