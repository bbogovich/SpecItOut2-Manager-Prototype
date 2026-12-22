# Specify

**App:** SpecItOut · **Stage:** Specify · **Personas:** 

## Use cases

### UC-SPEC-01 Pick up pushed requirements { #uc-spec-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-02](#scr-spec-02), [SCR-SHELL-06](shell.md#scr-shell-06) | [FL-SPEC-01](#fl-spec-01) |

**Serves.** [F-SPEC-1](../definition/features/specify.md#f-spec-1-pick-up-pushed-requirements-as-batches) · **Satisfies.** F-SPEC-1.AC1, F-SPEC-1.AC2, F-SPEC-1.AC3

**Goal.** See the requirements pushed from the definition arrive in a specification as a batch, stamped with their source version.

**Preconditions.**

1. A specification project is open and the person acts as Specification Maintainer of it.
2. A definition change set was applied and its hand-off was written (UC-DEF-04 S5).

**Trigger.** The person opens the Specify view (⌘2) or the Inbox row "New batch for F-12 in CallSheet-Spec".

**Main success scenario.**

1. The Incoming view lists batches, newest first: the work item each serves, how many requirements it holds, its definition version and its age (SCR-SPEC-02).
2. The person selects a batch; the detail shows each pushed issue with its requirement title, the criteria it implements and the definition version it was stamped with.
3. The lower list shows the other incoming issues of the specification: clarifications, corrections, proposed test cases and page-split proposals, each with type and source.
4. The person chooses Take into drafting on a batch; the app starts the spec-author agent on it and the batch's state becomes Drafting (SCR-SESS-01).

**Alternatives and exceptions.**

- **1a** a batch belongs to a feature flagged for architect review → its row shows "held for architect" and Take into drafting is disabled until the architect has approved its requirements (UXQ-1).
- **1b** nothing is incoming → "No incoming requirements" and the last version of the specification.
- **4a** an agent is already drafting the batch → Take into drafting shows the running session instead.

**Postconditions and record.** Nothing is written until S4; taking a batch starts the agent that opens a working branch for the issue.

**Gate.** None.

**Without the app.** In the specification project: `sio issues list --type requirement --label triage`, `sio issues show N`; the batch is the issues stamped with the same definition version in their `--spec-ref`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-02 Refine drafted requirements { #uc-spec-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | spec-author agent; spec-reviewer agent | — | [SCR-SPEC-03](#scr-spec-03), [SCR-DOC-03](docs.md#scr-doc-03), [SCR-SESS-01](sessions.md#scr-sess-01) | [FL-SPEC-01](#fl-spec-01) |

**Serves.** [F-SPEC-2](../definition/features/specify.md#f-spec-2-refine-drafted-requirements-with-agents) · **Satisfies.** F-SPEC-2.AC1, F-SPEC-2.AC2, F-SPEC-2.AC3, F-SPEC-2.AC4

**Goal.** Make clauses, prose and test cases precise and consistent with the rest of the specification, and see each change against the base.

**Preconditions.**

1. A batch is in drafting; its issues carry drafts on a working branch of the specification.

**Trigger.** The person opens the Inbox row "Refine drafts for F-12" or the batch's Open change set (SCR-SPEC-03).

**Main success scenario.**

1. The change-set review lists each drafted item with its kind (new, revision, correction) and a state: drafted, reviewed, ready (SCR-SPEC-03).
2. The person selects an item; the main pane shows the base text and the draft, with changed clauses marked, then its prose and its test cases with their diffs (SCR-DOC-03).
3. The person edits a clause directly in the draft; the edit is a change to the working branch with the person as author.
4. Or the person writes a comment and sends it to the spec-author agent; the issue is labelled feedback-provided and the agent revises in its session (SCR-SESS-01).
5. The app runs the checker for the change set (`sio change validate`) and shows its findings under the item; each finding names a clause.
6. When the spec-reviewer has passed an item and the checker is clean the person marks it Ready; the issue is labelled ready and the item counts toward the architect's decision.

**Alternatives and exceptions.**

- **5a** the check fails → Mark ready is disabled for the item and says which finding blocks.
- **3a** the base moved since the draft was begun (an apply merged) → the item shows "Base changed" with Compare three ways and Rebase draft.
- **2a** a draft touches an item that is generated or approved outside a draft → editing is refused; the item must be added to the change set first (`sio change start … ID`).

**Postconditions and record.** Edits are commits to the change branch by `human:<alias>`; comments and revisions are attributed to agents by name; approved text is unchanged.

**Gate.** Marking ready is a proposal, not a gate; the gate is UC-SPEC-04.

**Without the app.** `sio change start N R-CAL-004 --new R-CAL-009=requirements:calendar:time:"Call time" `, the skill sdd-specify (or sdd-revise for a revision), `sio change record N --kind revision --summary "…"`, `sio change validate N`, `sio issues label N --set ready`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-03 Annotate the specification { #uc-spec-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | PER-ARC | — | [SCR-SPEC-01](#scr-spec-01), [DLG-DOC-01](docs.md#dlg-doc-01) | — |

**Serves.** [F-SPEC-3](../definition/features/specify.md#f-spec-3-annotate-the-rendered-specification-to-file-a-clarification) · **Satisfies.** F-SPEC-3.AC1, F-SPEC-3.AC2, F-SPEC-3.AC3, F-SPEC-3.AC4

**Goal.** Select text in the rendered specification and file a clarification that joins the work item's batch.

**Preconditions.**

1. A specification site is built for the project's current version and the person is a Specification Maintainer or Architect.

**Trigger.** The person selects text in the rendered specification (SCR-SPEC-01) and presses ⇧⌘A, or chooses Annotate in the selection's popover.

**Main success scenario.**

1. The annotation composer opens beside the selection (DLG-DOC-01) with the quoted text, the page and heading path, and the specification version.
2. The person writes the note and chooses Save; the annotation is kept on this machine and appears highlighted on the page as unfiled.
3. The person chooses File as clarification on the annotation; the composer shows the requirement it cites and the work item it will join.
4. The app creates a specification issue of type clarification with the note, the quote, the anchor (page, heading path, quote, specification version) and a citation of the requirement (`sio issues create --type clarification --anchor-json …`).
5. The annotation turns to filed and links to the issue; the clarification appears in the requirement's work item batch (SCR-SPEC-02).

**Alternatives and exceptions.**

- **4a** the quote lies in generated text (a requirement table built from clauses) → the clarification cites the requirement's ID instead of the page text.
- **5a** `sio` fails → the annotation stays unfiled with the failed command and Retry (PAT-5).
- **2a** the specification is rebuilt before filing and the quote no longer matches → the annotation is shown as moved with the nearest passage and the old quote; the person confirms or re-anchors.

**Postconditions and record.** A clarification issue exists with the anchor and the person as author; the annotation records the issue number; unfiled annotations stay local only.

**Gate.** None.

**Without the app.** `sio notes add --page specification/calendar/R-CAL-004 --anchor-json '{…}' --body "…"` then `sio notes promote ID --type clarification --title "…"` or `sio issues create --type clarification --anchor-json …`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-04 Approve a specification change set { #uc-spec-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | spec-reviewer agent; sdd-apply agent session | — | [SCR-SPEC-03](#scr-spec-03), [DLG-GATE-01](dialogs.md#dlg-gate-01), [SCR-ARC-04](architect.md#scr-arc-04) | [FL-SPEC-01](#fl-spec-01) |

**Serves.** [F-SPEC-4](../definition/features/specify.md#f-spec-4-approve-and-apply-change-sets-with-versions-history-and-suspects) · **Satisfies.** F-SPEC-4.AC1, F-SPEC-4.AC2, F-SPEC-4.AC3

**Goal.** Approve the drafts of a change set as one decision; change records are written and the specification version moves.

**Preconditions.**

1. Every item of the change set is Ready, the checker is clean and the spec-reviewer has passed it.
2. The person acts as Architect of the specification; where the feature is flagged for architect review, the review has been approved in ArchItOut.

**Trigger.** The person opens the Inbox row "Approve change set for F-12" or presses Approve change set… in the change-set review (⌘↩).

**Main success scenario.**

1. The gate sheet opens (DLG-GATE-01) listing every ready draft as a line with its kind, its diff summary and its test cases, and the checker's result.
2. The sheet states the consequences: the new specification version, the items that become suspect, and the targets whose implementation will be told.
3. The person chooses Approve; the app labels each issue of the change set approved (`--actor human:<alias>`), one decision recorded per issue.
4. The app queues an apply entry for each issue and starts the apply: an agent runs sdd-apply, which writes the change records, raises the version, rebuilds the site, merges the working branch and closes the issue (SCR-SESS-01).
5. The change-set review shows the new version and each item as applied; the Inbox rows leave.
6. The person declares the specification ready for implementation in the architect's application (SCR-ARC-04); this app shows the declaration, it does not make it.

**Alternatives and exceptions.**

- **1a** a draft is not Ready or fails the check → it is listed as excluded with the reason; the person approves the rest or returns.
- **3a** the person chooses Request changes with a reason on one item → that issue is labelled feedback-provided and the others stay ready.
- **3b** the person chooses Reject → the issue is closed as not planned with the reason; the working branch is kept for reference.
- **4a** apply fails (merge conflict, check) → the issue stays approved, the agent's tab shows the failure, and the Inbox shows "Apply failed" (PAT-5).

**Postconditions and record.** Each issue is labelled approved by `human:<alias>` with the acting role; the specification version is raised; a change record exists per item.

**Gate.** The Specify gate. Only the Architect decides it; evidence: the drafts against their base, the reviewer's pass, the clean check. An agent never approves.

**Without the app.** `sio change validate N`, `sio issues label N --set approved --actor human:ben`, then `sio issues enqueue --action apply N` with the skill sdd-apply (or `sio change apply N --bump minor --summary "…"`).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-05 Correct a requirement at its source { #uc-spec-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-01](#scr-spec-01) | — |

**Serves.** [F-SPEC-2](../definition/features/specify.md#f-spec-2-refine-drafted-requirements-with-agents)

**Goal.** A requirement that contradicts the feature requirement it implements is raised with the architect or the product owner and corrected there first.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-06 Browse requirement history { #uc-spec-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-01](#scr-spec-01), [SCR-TRC-01](trace.md#scr-trc-01) | — |

**Serves.** [F-SPEC-4](../definition/features/specify.md#f-spec-4-approve-and-apply-change-sets-with-versions-history-and-suspects) · **Satisfies.** F-SPEC-4.AC4, F-SPEC-4.AC5

**Goal.** See a requirement's versions, its change records and what cites it.

**Preconditions.**

1. The requirement has been applied at least once.

**Trigger.** The person selects a requirement ID chip in any view, or opens the requirement in the rendered specification (SCR-SPEC-01) and chooses History.

**Main success scenario.**

1. The history pane lists the requirement's versions, newest first, each with its change record kind, summary, issue and date (SCR-SPEC-01).
2. The person selects two versions; the pane shows the clauses compared.
3. The Cited by tab lists the designs, other requirements, test cases and implementation ledger rows that cite the requirement, and marks each suspect one (SCR-TRC-01).
4. The person selects a suspect row to open it, or confirms it unchanged in the confirmation sheet (DLG-TRC-01).

**Alternatives and exceptions.**

- **1a** the requirement is new in the current draft → the history shows its draft only.
- **3a** a citing item is in another repository that is not in the workspace → the row shows the ID and the project to add.

**Postconditions and record.** Nothing is written except a confirmation of a suspect (S4), recorded by `human:<alias>`.

**Gate.** None.

**Without the app.** `sio-docs show R-CAL-004 --history`, `sio-docs lens R-CAL-004`, `sio-docs changes 1.1.0 1.2.0 --each --why`, `sio-docs suspects`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-07 Resolve cross-specification conflicts { #uc-spec-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-01](#scr-spec-01) | — |

**Serves.** [F-SPEC-4](../definition/features/specify.md#f-spec-4-approve-and-apply-change-sets-with-versions-history-and-suspects)

**Goal.** Find duplicated or conflicting requirements across specifications and settle them.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-08 Audit a specification and file corrections { #uc-spec-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-01](#scr-spec-01), [SCR-SPEC-02](#scr-spec-02) | — |

**Serves.** [F-SPEC-4](../definition/features/specify.md#f-spec-4-approve-and-apply-change-sets-with-versions-history-and-suspects)

**Goal.** Run the periodic audit; each contradiction or gap is filed as a correction for the architect to approve.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-09 Review a test case proposed from implementation { #uc-spec-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-02](#scr-spec-02) | — |

**Serves.** [F-SPEC-1](../definition/features/specify.md#f-spec-1-pick-up-pushed-requirements-as-batches)

**Goal.** Review a test case proposed by an edge test from implementation: accept it or decide the behaviour.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-10 Act on a page-split issue { #uc-spec-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-02](#scr-spec-02), [SCR-DOC-01](docs.md#scr-doc-01) | — |

**Serves.** [F-SPEC-1](../definition/features/specify.md#f-spec-1-pick-up-pushed-requirements-as-batches)

**Goal.** When a page is over budget, review the proposed split; IDs are kept and a stub records where requirements went.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-11 Check and preview a definition or specification tree { #uc-spec-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-DOC-01](docs.md#scr-doc-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | — |

**Serves.** [F-SPEC-4](../definition/features/specify.md#f-spec-4-approve-and-apply-change-sets-with-versions-history-and-suspects)

**Goal.** Build and preview a definition or specification site and see the checker's findings before committing.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SPEC-12 Set requirement prerequisites and product scope { #uc-spec-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SM | — | — | [SCR-SPEC-03](#scr-spec-03) | — |

**Serves.** [F-SPEC-2](../definition/features/specify.md#f-spec-2-refine-drafted-requirements-with-agents)

**Goal.** Set requires between requirements and narrow one with Applies to or a product variant, so that ordering, coverage and verification count only what applies.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-SPEC-01 Specification change set { #fl-spec-01 }

Use case [UC-SPEC-01](#uc-spec-01), [UC-SPEC-02](#uc-spec-02), [UC-SPEC-04](#uc-spec-04) · screens [SCR-SPEC-02](#scr-spec-02), [SCR-SHELL-06](shell.md#scr-shell-06), [SCR-SPEC-03](#scr-spec-03), [SCR-DOC-03](docs.md#scr-doc-03), [SCR-SESS-01](sessions.md#scr-sess-01), [DLG-GATE-01](dialogs.md#dlg-gate-01), [SCR-ARC-04](architect.md#scr-arc-04)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Definition applied; requirements pushed"])
  N2["Maintainer sees the batch and takes it into drafting"]
  N3["spec-author drafts clauses, prose and test cases on a working branch"]:::agent
  N4["spec-reviewer reviews; checker validates"]:::agent
  N5["Maintainer refines the drafts against the base"]
  N6{"All drafts ready and the check clean?"}
  N7["Architect opens the change set"]
  N8[["Specify gate: approve change set"]]:::gate
  N9["sdd-apply writes change records, raises the version, rebuilds the site"]:::agent
  N10["Architect declares the specification ready for implementation"]
  N11(["Specification version moved; implementation told"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 -- "yes" --> N7
  N6 -- "no" --> N5
  N7 --> N8
  N8 --> N9
  N9 --> N10
  N10 --> N11
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** A specification change set from the pushed batch to a new specification version.

## Screens and dialogs

### SCR-SPEC-01 Specification document with annotations { #scr-spec-01 }

**Kind:** View · **Use cases:** [UC-SPEC-03](#uc-spec-03), [UC-SPEC-05](#uc-spec-05), [UC-SPEC-06](#uc-spec-06), [UC-SPEC-07](#uc-spec-07), [UC-SPEC-08](#uc-spec-08) · **Status:** draft

**Purpose.** The rendered specification is the documentation viewer with the annotation layer and the requirement's history beside it.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Specification document — SpecItOut", id: "SCR-SPEC-01", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Specification 1.2.0 ▸ Calendar ▸ Call times").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Pill(text: "1.2.0", tint: "#868e96")
      Button("Annotations", systemImage: "bubble.left")
    }.id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "R-CAL-004"); Text("Call time per department").font(.title3) }
      Text("The calendar stores one call time for each department on a shoot day.").font(.callout)
      Text("A call time is a time of day in the shoot's time zone; it applies to every crew member of the department, including night shoots.").font(.callout).background("#fff3bf").id("E2").callout(2, alignment: .topTrailing).ref("F-SPEC-3.AC1")
      Text("TC-CAL-011  A department with no call time inherits the day's default.").font(.caption).foregroundStyle(.secondary)
    }.padding(10).border(.separator).cornerRadius(6)
    Text("Rendered from the specification site at version 1.2.0. Select text to annotate.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    SegmentedControl(items: ["Annotations", "History", "Cited by"], selected: "Annotations")
    VStack(alignment: .leading, spacing: 4) {
      HStack { Pill(text: "unfiled", tint: "#f08c00"); Text("ana").font(.caption) }
      Text("\"including night shoots\" — is a night shoot's time local to the location?").font(.caption)
      Button("File as clarification").buttonStyle(.borderedProminent)
    }.padding(8).border(.separator).cornerRadius(6)
    VStack(alignment: .leading, spacing: 4) {
      HStack { Pill(text: "filed", tint: "#2f9e44"); IDChip(id: "#63") }
      Text("\"every crew member\" — includes freelancers?").font(.caption)
    }.padding(8).border(.separator).cornerRadius(6)
    Text("History: 1.2.0 revision · 1.0.0 added").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 280).id("E3").callout(3, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["⏺ sio notes add --page specification/calendar/R-CAL-004 --body \"…\"", "⏺ sio issues create --type clarification --anchor-json …"])
}
```

**States.**

- state unbuilt: no site is built for this version → "Build the site" runs `sio-docs build` and shows its output
- state moved: an annotation's quote no longer matches after a rebuild → the note is listed as moved with the old quote and the nearest passage
- state stale: the build failed → banner with the failed command and Retry (PAT-5)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Page bar | the page's path in the specification and its version | the breadcrumb opens the sections of the page; Annotations shows or hides the layer |
| Annotated text | the requirement text as rendered by the specification site | selection opens the annotation composer (DLG-DOC-01); an annotated passage is highlighted; clicking one selects its note |
| Side pane | Annotations, History and Cited by for the requirement in view | Annotations lists unfiled and filed notes; History lists versions and change records; Cited by lists citing items with suspects marked |

</div>

**Entry and exit.**

- entry: Specify in the view picker (⌘2) then a requirement; any requirement ID chip in the suite opens it here
- File as clarification on a note creates the clarification issue (UC-SPEC-03); the note then shows its issue chip
- a row in Cited by opens the item; a suspect row offers Confirm unchanged (DLG-TRC-01)
- Compare opens two versions of the requirement against each other

### SCR-SPEC-02 Incoming batches and spec issues { #scr-spec-02 }

**Kind:** View · **Use cases:** [UC-SPEC-01](#uc-spec-01), [UC-SPEC-08](#uc-spec-08), [UC-SPEC-09](#uc-spec-09), [UC-SPEC-10](#uc-spec-10) · **Status:** draft

**Purpose.** The incoming work of a specification: what the definition pushed and what readers filed.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Incoming batches — SpecItOut", id: "SCR-SPEC-02", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Incoming").font(.title2)
    Text("Batches from the definition").font(.headline)
    List {
      Row("F-12 · Call times per department", subtitle: "4 requirements · from definition 0.4.0 · 2 hours", detail: "ready to draft").selected()
      Row("F-14 · Export a call sheet as PDF", subtitle: "3 requirements · from definition 0.5.0 · 1 day", detail: "held for architect")
      Row("F-9 · Shoot day calendar", subtitle: "2 requirements · drafting · spec-author working", detail: "drafting")
    }.id("E1").callout(1, alignment: .topTrailing).ref("F-SPEC-1.AC1")
    Text("Other incoming issues").font(.headline)
    List {
      Row("#63 clarification · every crew member includes freelancers?", subtitle: "annotation on R-CAL-004 · ana", detail: "triage")
      Row("#61 test case · edge test found a gap in R-CAL-002", subtitle: "from CallSheet-macOS", detail: "triage")
    }.id("E2").callout(2, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-12 batch").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "def 0.4.0", tint: "#868e96") }
    Text("R-CAL-004 call time per department (revision)").font(.caption)
    Text("R-CAL-009 default call time (new)").font(.caption)
    Text("R-CAL-010 night shoot call time (new)").font(.caption)
    Text("R-CAL-011 call time copy (new)").font(.caption)
    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top)
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["Spec author · F-9", "Terminal"], lines: ["⏺ sdd-specify F-9", "⏺ sio change validate 58  ok"])
}
```

**States.**

- state empty: nothing incoming → "No incoming requirements" and the current specification version
- state held: a batch awaits the architect → the row says "held for architect" and the inspector names what is missing
- state stale: a refresh failed → banner naming the failed command with Retry (PAT-5)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Batches | requirements pushed from the definition, grouped by the work item they serve | each row shows the work item, requirement count, definition version, age and state: ready to draft, drafting, held for architect |
| Other incoming | clarifications, corrections, proposed test cases and page-split proposals filed in the specification | each row shows type, citation, author and state; a row opens its detail |
| Take into drafting | starts the spec-author agent on the selected batch | primary; disabled with the reason for a batch held for architect review or already drafting |

</div>

**Entry and exit.**

- entry: Specify in the view picker (⌘2), the Incoming list is the Maintainer's home
- Take into drafting starts an agent session (DLG-SESS-01) and, when it finishes, the batch's change set opens in SCR-SPEC-03
- a row's ID chip opens the issue; a clarification row opens the annotation's page (SCR-SPEC-01)

### SCR-SPEC-03 Change set review { #scr-spec-03 }

**Kind:** View · **Use cases:** [UC-SPEC-02](#uc-spec-02), [UC-SPEC-04](#uc-spec-04), [UC-SPEC-12](#uc-spec-12) · **Status:** draft

**Purpose.** The change set as the architect and the maintainer see it: every draft against its base, with the evidence for one decision.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", id: "SCR-SPEC-03", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Architect", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-12").font(.title2)
      Pill(text: "ready for approval", tint: "#f08c00")
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").callout(1, alignment: .top).ref("F-SPEC-4.AC1")
    }
    HStack(alignment: .top, spacing: 10) {
      List {
        Row("R-CAL-004 revision", subtitle: "3 clauses changed · 2 test cases", detail: "ready").selected()
        Row("R-CAL-009 new", subtitle: "5 clauses · 3 test cases", detail: "ready")
        Row("R-CAL-010 new", subtitle: "4 clauses · 2 test cases", detail: "ready")
        Row("R-CAL-011 new", subtitle: "check: C3 names no condition", detail: "failing")
      }.frame(width: 300).id("E2").callout(2, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 6) {
        HStack { IDChip(id: "R-CAL-004"); Text("Base 1.2.0 → draft").font(.caption).foregroundStyle(.secondary) }
        Text("− C2: The calendar stores one call time for each shoot day.").font(.caption).foregroundStyle("#e03131")
        Text("+ C2: The calendar stores one call time for each department on a shoot day.").font(.caption).foregroundStyle("#2f9e44")
        Text("  C3: A call time is a time of day in the shoot's time zone.").font(.caption)
        Text("+ TC-CAL-011: A department with no call time inherits the day's default.").font(.caption).foregroundStyle("#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing).ref("F-SPEC-2.AC1")
    }
    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131").id("E4").callout(4, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    Text("spec-reviewer: passed 3 of 4").font(.caption)
    Text("Check: 1 finding").font(.caption)
    Text("Will become suspect: SCR-12, TC-MAC-30").font(.caption).foregroundStyle(.secondary)
    Button("Comment…")
  }
  .padding(10).frame(width: 250).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Spec author · F-12", "Terminal"], lines: ["⏺ sio change validate 62", "  R-CAL-011 C3: names no condition", "⏺ revising R-CAL-011"])
}
```

**States.**

- state no-changes: nothing drafted yet → "No drafts yet" with Take into drafting (SCR-SPEC-02)
- state base-changed: the base moved since the drafts were begun → each affected item shows "Base changed" with Compare three ways and Rebase draft
- state applying: apply is running after approval → the list shows each item as applying with the agent's tab
- state read-only: the person is not the Architect → Approve change set… is not shown and the reason is in the header

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Approve change set… | the Specify gate | primary; visible to the Architect only; disabled with the reason while no item is ready; opens the gate sheet (DLG-GATE-01) on the ready items |
| Item list | the drafted items with kind and state: drafted, reviewed, ready, failing | selecting an item shows its diff; Mark ready is available to the Maintainer on a reviewed item with a clean check |
| Diff | the base text against the draft for clauses, prose and test cases | changed lines are marked with text signs as well as colour; Edit changes the draft in place; Comment… sends feedback to the spec-author agent |
| Exclusion notice | the items left out of the decision and why | lists failing or not-ready items; shown only when some are |
| Evidence | the reviewer's pass, the checker's findings and the items that will become suspect | read-only; chips open the items |

</div>

**Entry and exit.**

- entry: an Inbox row "Approve change set for F-12"; Open change set in SCR-SPEC-02
- ⌘↩ opens the gate sheet when E1 is enabled (DLG-GATE-01)
- the architect's detail of a feature flagged for review opens in ArchItOut (SCR-ARC-04, APP-7)

## UX requirements

### UXR-SPEC-001 Annotations on a specification file clarifications { #uxr-spec-001 }

A question about a sentence is useless if it loses the sentence. The note keeps the quote and the version, and goes where the work is.

| | Statement |
|---|---|
| C1 | An annotation on a specification file as a clarification issue that carries the page, heading path, quoted text and specification version MUST join the batch of the work item its requirement serves. |
| C2 | An unfiled annotation MUST persist locally across restarts and MUST NOT be sent anywhere until the person files it. |
| C3 | After a rebuild an annotation whose quote no longer matches MUST be marked as moved and MUST NOT be silently re-anchored. |
| V1 | File an annotation and find its clarification, with the quote, in the work item's batch. |
| V2 | Quit with an unfiled annotation and reopen; it is still there and no issue exists. |
| V3 | Edit the quoted sentence, rebuild, and see the annotation marked as moved. |
