# Architect bridge

**App:** ArchItOut · **Stage:** Architect · **Personas:** 

## Use cases

### UC-ARC-01 Work the architect queue { #uc-arc-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-01](#scr-arc-01) | — |

**Serves.** [F-ARC-1](../definition/features/architect.md#f-arc-1-give-the-verdict-and-allocation) · **Satisfies.** F-ARC-1.AC1

**Goal.** See every work item waiting on the architect and choose the next.

**Preconditions.**

1. A workspace is open; the person holds the Architect role in at least one project.

**Trigger.** ArchItOut opens on the Queue view (⌘1).

**Main success scenario.**

1. The queue lists designs awaiting a verdict, features open for an optional evaluation, features awaiting architect review (with their pending specification issues and whether the impact analysis has run), items to declare spec-ready, and architecture items (SCR-ARC-01).
2. The architect selects a row; the inspector shows its evidence and the action it needs (SCR-ARC-01).
3. The primary action opens the owning screen: verdict (SCR-ARC-02), review (SCR-ARC-04), spec-ready (DLG-ARC-04) (SCR-ARC-01).

**Alternatives and exceptions.**

- **1a** nothing waits → "Nothing waits on you as Architect" and what agents are doing.
- **3a** the row's decision is the Product Owner's (the design gate) → "Open in SpecItOut".

**Postconditions and record.** Nothing is recorded by looking.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio issues list --label ready` per design-tier project; `sio-docs ...`; the app composes the queue (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-02 Evaluate a feature's feasibility { #uc-arc-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-02](#scr-arc-02), [DLG-ARC-01](#dlg-arc-01) | — |

**Serves.** [F-ARC-1](../definition/features/architect.md#f-arc-1-give-the-verdict-and-allocation)

**Goal.** Optionally judge a feature feasible, feasible with conditions, or not, with its technical impact; advisory, never blocks the definition.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-03 Return a feature to the Product Owner { #uc-arc-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [DLG-ARC-02](#dlg-arc-02) | — |

**Serves.** [F-ARC-1](../definition/features/architect.md#f-arc-1-give-the-verdict-and-allocation)

**Goal.** Send an infeasible or unclear feature back with the reason and a suggested change request or question.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-04 Give the design verdict and allocation { #uc-arc-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | verdict-drafter agent | — | [SCR-ARC-02](#scr-arc-02), [SCR-ARC-03](#scr-arc-03), [DLG-ARC-01](#dlg-arc-01) | — |

**Serves.** [F-ARC-1](../definition/features/architect.md#f-arc-1-give-the-verdict-and-allocation) · **Satisfies.** F-ARC-1.AC2, F-ARC-1.AC3, F-ARC-1.AC4

**Goal.** Judge a design feasible and record which components own it, so the design is ready for the Product Owner's approval.

**Preconditions.**

1. A design change is `ready` with the verdict-drafter agent's draft verdict.

**Trigger.** A row "Verdict" in the architect queue (SCR-ARC-01).

**Main success scenario.**

1. The feasibility view shows the design, the feature's criteria, the agent's drafted verdict and the architecture it touches (SCR-ARC-02).
2. The architect edits the verdict (feasible, feasible with conditions, not feasible) and its reason (DLG-ARC-01).
3. The architect picks the components and specifications that own the design in the allocation pane (SCR-ARC-03).
4. The architect clicks Record verdict; a feasible verdict marks the design ready for the Product Owner (DLG-ARC-01).

**Alternatives and exceptions.**

- **2a** not feasible → the design returns to the designer with the reason (DLG-ARC-02 for a feature).

**Postconditions and record.** A verdict comment with the actor and the allocation is on the design issue.

**Gate.** The architect's verdict, before the Product Owner's gate.

**Without the app.** The `sdd-design-triage` skill with the verdict-drafter agent; the verdict is commented with `sio issues comment <id>`; there is no `sio verdict` yet (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-05 Flag a feature for architect review { #uc-arc-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-02](define.md#scr-def-02), [DLG-DEF-02](define.md#dlg-def-02) | — |

**Serves.** [F-ARC-2](../definition/features/architect.md#f-arc-2-architect-review-of-flagged-features)

**Goal.** Flag a feature or a change request in its definition as requiring architect review; the requirements wait for the architect's approval. Owned by SpecItOut, shown here for the architect.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-06 Run the architect review { #uc-arc-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | spec-author, architecture-author, architecture-reviewer agents | — | [SCR-ARC-01](#scr-arc-01), [SCR-ARC-04](#scr-arc-04) | — |

**Serves.** [F-ARC-2](../definition/features/architect.md#f-arc-2-architect-review-of-flagged-features) · **Satisfies.** F-ARC-2.AC1

**Goal.** Run the architect review on a flagged feature when the architect chooses.

**Preconditions.**

1. A feature is flagged for architect review and its parent issue exists.

**Trigger.** Run review on the row in the queue (SCR-ARC-01).

**Main success scenario.**

1. The app opens an agent session in the specification repository with the review skill and the parent issue (SCR-ARC-04).
2. The skill creates or amends the requirement sub-issues and analyses impact on the architecture and data model with integrity checks (SCR-ARC-04).
3. The Review view shows the progress and the result as it arrives (SCR-ARC-04).

**Alternatives and exceptions.**

- **1a** the plugins have no architect-review skill yet → the app says "needs a client command not yet in the plugins (UXQ-1)" and offers `sdd-architect` instead.

**Postconditions and record.** Requirements and the architecture draft are written; nothing is approved.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sdd-architect` skill in a session (agents spec-author, architecture-author, architecture-reviewer); `sdd-architect-review` is not built (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-07 Review the architecture impact summary { #uc-arc-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-04](#scr-arc-04) | — |

**Serves.** [F-ARC-2](../definition/features/architect.md#f-arc-2-architect-review-of-flagged-features) · **Satisfies.** F-ARC-2.AC2, F-ARC-2.AC3

**Goal.** See what the feature changes in the architecture and the data model, whether the architecture stays intact, and how requirements map onto it.

**Preconditions.**

1. The impact analysis has run for the flagged feature.

**Trigger.** The row in the queue, or the Review view (⌘2).

**Main success scenario.**

1. The summary lists the architecture and data-model items added, changed or removed, with a link to each (SCR-ARC-04).
2. The integrity results list each check as passing or failing (SCR-ARC-04).
3. The mapping shows each planned requirement against the architecture items it touches (SCR-ARC-04).
4. Open in the Architecture view shows the detail (SCR-ARC-04).

**Alternatives and exceptions.**

- **1a** the analysis has not run → the view offers Run review (UC-ARC-06).

**Postconditions and record.** Nothing is recorded by reading.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio-docs show <A-ID>` and `sio-docs changes <from> <to> --tier specification`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-08 Send architecture feedback { #uc-arc-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [DLG-ARC-03](#dlg-arc-03) | — |

**Serves.** [F-ARC-2](../definition/features/architect.md#f-arc-2-architect-review-of-flagged-features)

**Goal.** Challenge the requirements or the proposed architecture change with corrections, which the agents process as feedback-provided; or challenge the design.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-09 Watch the definition and specifications { #uc-arc-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-05](#scr-arc-05) | — |

**Serves.** [F-ARC-3](../definition/features/architect.md#f-arc-3-architecture-items-and-the-upstream-watch)

**Goal.** See what changed upstream and in the specifications since last look, and what it makes suspect.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-10 Declare spec-ready { #uc-arc-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-01](#scr-arc-01), [DLG-ARC-04](#dlg-arc-04) | — |

**Serves.** [F-ARC-3](../definition/features/architect.md#f-arc-3-architecture-items-and-the-upstream-watch) · **Satisfies.** F-ARC-3.AC3

**Goal.** Declare a work item ready per target once its pushed requirements are applied in every target specification.

**Preconditions.**

1. The work item's requirements are applied in at least one target specification.

**Trigger.** Declare spec-ready on the row in the queue (SCR-ARC-01).

**Main success scenario.**

1. The sheet lists each target with whether the requirements are applied there (DLG-ARC-04).
2. The architect ticks the targets and confirms (DLG-ARC-04).

**Alternatives and exceptions.**

- **2a** a target is unapplied → it cannot be ticked; the reason is shown.

**Postconditions and record.** Spec-ready is recorded per target with the actor.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio handoff --to <path>` then `sio issues label` by a person; per-target spec-ready needs a client command not yet in the plugins (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-11 Review agent-drafted architecture items { #uc-arc-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-06](#scr-arc-06) | — |

**Serves.** [F-ARC-3](../definition/features/architect.md#f-arc-3-architecture-items-and-the-upstream-watch)

**Goal.** Read A-, M- and ADR- drafts with the reviewer's findings.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-12 Approve an architecture change { #uc-arc-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-06](#scr-arc-06), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-ARC-3](../definition/features/architect.md#f-arc-3-architecture-items-and-the-upstream-watch)

**Goal.** Decide the architecture change; its change records are written.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-13 Edit architecture in ArchItOut { #uc-arc-13 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-06](#scr-arc-06) | — |

**Serves.** [F-ARC-3](../definition/features/architect.md#f-arc-3-architecture-items-and-the-upstream-watch)

**Goal.** Open the specification in ArchItOut and return with drafts.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-14 Start a technical change with no feature behind it { #uc-arc-14 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-01](#scr-arc-01), [SCR-ARC-06](#scr-arc-06) | — |

**Serves.** [F-ARC-3](../definition/features/architect.md#f-arc-3-architecture-items-and-the-upstream-watch)

**Goal.** Open architect work (non-functional, compliance, platform) where the architecture leads and requirements are derived from it.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-ARC-15 Approve the requirements after architect review { #uc-arc-15 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-ARC-04](#scr-arc-04), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-ARC-01](#fl-arc-01) |

**Serves.** [F-ARC-2](../definition/features/architect.md#f-arc-2-architect-review-of-flagged-features) · **Satisfies.** F-ARC-2.AC4

**Goal.** Approve the feature's requirements and the proposed architecture change so they go on to the change set.

**Preconditions.**

1. The impact summary has been read and integrity checks pass or are accepted.

**Trigger.** Approve requirements… in the Review view (SCR-ARC-04).

**Main success scenario.**

1. The gate sheet shows the summary, mapping and checks (DLG-GATE-01).
2. The architect approves; the architect-review label is removed and the requirements and architecture change move to ready (DLG-GATE-01).

**Alternatives and exceptions.**

- **2a** checks fail → the sheet requires either feedback (UC-ARC-08) or a recorded override with a reason.

**Postconditions and record.** Approval is recorded with the actor `human:<alias>`.

**Gate.** Architect approval; agents never approve.

**Without the app.** `sio issues label <id> --set approved` by a person; the `architect-review` label is not in the plugins yet (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-ARC-01 The architect bridge { #fl-arc-01 }

Use case [UC-ARC-15](#uc-arc-15) · screens [SCR-ARC-04](#scr-arc-04), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Design change ready"])
  N2["Verdict drafted"]:::agent
  N3[["Architect records the verdict"]]:::gate
  N4[["Product Owner approves the design"]]:::gate
  N5["Apply the change; hand off"]
  N6{"Flagged for architect review?"}
  N7["Architect review runs"]:::agent
  N8{"Feedback needed?"}
  N9["Send architecture feedback; agents correct"]
  N10[["Architect approves the requirements"]]:::gate
  N11(["Change set; spec-ready declared"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 -- "yes" --> N7
  N6 -- "no" --> N11
  N7 --> N8
  N8 -- "yes" --> N9
  N8 -- "no" --> N10
  N9 --> N7
  N10 --> N11
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** From the design verdict to spec-ready, with the architect review loop for flagged features.

## Screens and dialogs

### DLG-ARC-01 Feasibility verdict { #dlg-arc-01 }

**Kind:** Sheet · **Use cases:** [UC-ARC-02](#uc-arc-02), [UC-ARC-04](#uc-arc-04) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name DLG-ARC-01

### DLG-ARC-02 Return to Product Owner { #dlg-arc-02 }

**Kind:** Sheet · **Use cases:** [UC-ARC-03](#uc-arc-03) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name DLG-ARC-02

### DLG-ARC-03 Architecture feedback { #dlg-arc-03 }

**Kind:** Sheet · **Use cases:** [UC-ARC-08](#uc-arc-08) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name DLG-ARC-03

### DLG-ARC-04 Declare spec-ready { #dlg-arc-04 }

**Kind:** Sheet · **Use cases:** [UC-ARC-10](#uc-arc-10) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name DLG-ARC-04

### SCR-ARC-01 Architect queue { #scr-arc-01 }

**Kind:** View · **Use cases:** [UC-ARC-01](#uc-arc-01), [UC-ARC-06](#uc-arc-06), [UC-ARC-10](#uc-arc-10), [UC-ARC-14](#uc-arc-14) · **Status:** draft

**Purpose.** Everything that waits on the architect, in one list.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Architect queue", id: "SCR-ARC-01", device: .desktop, chrome: "macos")

SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Waiting on you as Architect").font(.title2)
    List {
      Row("Verdict · SCR-CALL-02 Department list", subtitle: "design · 1 day · feasible drafted", detail: "verdict").selected()
      Row("Review · F-12 Call times per department", subtitle: "flagged · impact analysis not run · 3 specification issues pending", detail: "review")
      Row("Evaluate · F-15 Shot list import", subtitle: "optional · advisory", detail: "evaluate")
      Row("Spec-ready · F-09 Crew roster", subtitle: "applied in 1 of 2 targets", detail: "spec-ready")
      Row("Draft · A-DATA-3 Roster model", subtitle: "architecture item · drafted", detail: "item")
    }
    .id("E1").callout(1, alignment: .topTrailing)
    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    IDChip(id: "SCR-CALL-02")
    Text("Feasible, drafted by verdict-drafter").font(.caption)
    Button("Give verdict…").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 280).id("E2").callout(2, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["verdict-drafter · SCR-CALL-02"], lines: ["⏺ draft verdict: feasible; owner M-ROSTER"])
}
```

**States.**

- state empty: nothing waits → "Nothing waits on you as Architect" and what agents are doing

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Queue | designs awaiting a verdict, features to evaluate, features awaiting architect review, spec-ready items and architecture items | grouped by kind, oldest first; a review row shows whether the impact analysis has run and how many specification issues are pending |
| Evidence inspector | the selected row's item, report and the action it needs | the primary action is Give verdict…, Review, Declare spec-ready or Open in SpecItOut |
| Ownership note | decisions that belong to other roles | Product Owner gates open in SpecItOut |

</div>

**Entry and exit.**

- entry: ⌘1; the home view of ArchItOut after the Inbox
- Return opens the owning screen (SCR-ARC-02, SCR-ARC-04 or DLG-ARC-04)

### SCR-ARC-02 Feasibility evaluation { #scr-arc-02 }

**Kind:** View · **Use cases:** [UC-ARC-02](#uc-arc-02), [UC-ARC-04](#uc-arc-04) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name SCR-ARC-02

### SCR-ARC-03 Allocation: components and specifications { #scr-arc-03 }

**Kind:** Pane · **Use cases:** [UC-ARC-04](#uc-arc-04) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name SCR-ARC-03

### SCR-ARC-04 Architect review { #scr-arc-04 }

**Kind:** View · **Use cases:** [UC-SPEC-04](specify.md#uc-spec-04), [UC-ARC-06](#uc-arc-06), [UC-ARC-07](#uc-arc-07), [UC-ARC-15](#uc-arc-15) · **Status:** draft

**Purpose.** The architect review: impact on the architecture, integrity checks, requirement mapping and the approval.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Architect review", id: "SCR-ARC-04", device: .desktop, chrome: "macos")

SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Review", role: "Architect", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("F-12 Call times per department").font(.title3); Pill(text: "architect review", tint: "#7048e8"); Spacer(); Button("Run review", systemImage: "play.fill") }
    VStack(alignment: .leading, spacing: 4) {
      Text("Impact on architecture and data model").font(.headline)
      Row("M-CALL added", subtitle: "data model · CallTime, Department link")
      Row("A-SCHED changed", subtitle: "component · adds notify-affected")
    }
    .id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Integrity checks").font(.headline)
      Label("References resolve", systemImage: "checkmark.circle.fill")
      Label("Layer rule: no UI-to-data call", systemImage: "exclamationmark.triangle.fill")
    }
    .id("E2").callout(2, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Requirements mapped onto architecture").font(.headline)
      Row("R-CAL-004 call time per department", subtitle: "→ M-CALL, A-SCHED")
      Row("R-CAL-005 affected crew shown", subtitle: "→ A-SCHED")
    }
    .id("E3").callout(3, alignment: .topTrailing)
    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Parent issue").font(.headline)
    IDChip(id: "#61")
    Text("3 requirement sub-issues").font(.caption)
  }
  .padding(10).frame(width: 260).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["architecture-reviewer · F-12"], lines: ["⏺ integrity: 1 warning (layer rule)"])
}
```

**States.**

- state not run: no analysis → the summary is empty with Run review
- state running: the review session is working → progress and the dock tab (PAT-2)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Impact summary | architecture and data-model items added, changed or removed by the feature | each links to the Architecture view |
| Integrity results | each check as passing or failing | a failing check is listed with its rule |
| Requirement mapping | each planned requirement mapped to the architecture items it touches | read-only; a requirement mapped to nothing is marked |
| Approve requirements… | opens the gate sheet (DLG-GATE-01) | disabled until the analysis has run; Send feedback… opens DLG-ARC-03 |
| Parent issue | the flagged feature's parent issue and its requirement sub-issues | needs a client command not yet in the plugins (UXQ-1) |

</div>

**Entry and exit.**

- entry: Review in the queue (⌘2)

### SCR-ARC-05 Upstream watch { #scr-arc-05 }

**Kind:** View · **Use cases:** [UC-ARC-09](#uc-arc-09) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name SCR-ARC-05

### SCR-ARC-06 Architecture items { #scr-arc-06 }

**Kind:** View · **Use cases:** [UC-ARC-11](#uc-arc-11), [UC-ARC-12](#uc-arc-12), [UC-ARC-13](#uc-arc-13), [UC-ARC-14](#uc-arc-14) · **Status:** stub

**Purpose.** To be designed.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: see the use cases that name SCR-ARC-06

## UX requirements


