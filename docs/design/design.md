# Design

**App:** MockItOut · **Stage:** Design · **Personas:** 

## Use cases

### UC-DES-01 Pick a feature to design { #uc-des-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-01](#scr-des-01) | — |

**Serves.** [F-DES-1](../definition/features/design.md#f-des-1-design-feature-by-feature-in-mockitdown)

**Goal.** Work one feature at a time with its criteria, existing designs and pending design issues in view.

**Preconditions.** _To write._

**Trigger.** The designer chooses a feature in the Features view.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-02 Start a new design { #uc-des-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [DLG-DES-01](#dlg-des-01) | — |

**Serves.** [F-DES-1](../definition/features/design.md#f-des-1-design-feature-by-feature-in-mockitdown)

**Goal.** File a design issue for a new screen, flow or component with the feature preassigned.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-03 Design in MockItOut and bring the drafts back { #uc-des-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-01](#scr-des-01), [DLG-DES-02](#dlg-des-02) | — |

**Serves.** [F-DES-1](../definition/features/design.md#f-des-1-design-feature-by-feature-in-mockitdown) · **Satisfies.** F-DES-1.AC3, F-DES-1.AC4

**Goal.** Open a design item, edit it as canvas, prompt or source over one file, and see the drafts and their state wherever the design is shown.

**Preconditions.**

1. A design item or a design issue exists; the designer is acting as UX Designer.

**Trigger.** Open in MockItOut from SpecItOut (DLG-DES-02), a deep link `mockitout://open?project=…&id=…&issue=…`, or the item in the Features view.

**Main success scenario.**

1. MockItOut opens the item on the Canvas view with the mockup rendered (SCR-DES-01).
2. The designer edits on the canvas, or switches to Prompt to ask the ux-designer agent, or to Source to edit the text; the three views show the same file (SCR-DES-01).
3. The edit is held as a draft of the item; the item shows "draft" in every app of the suite within five seconds (SCR-DES-01).
4. The designer clicks Submit change; the draft is recorded on the issue (SCR-DES-01).

**Alternatives and exceptions.**

- **1a** the item already has a draft by another session → MockItOut names the owner and opens read-only (PAT-2).

**Postconditions and record.** A draft exists under the item and a record on the issue; the stored design is unchanged until applied.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio change start <issue> <item>`; edit `<item>/.draft/*.mockitdown`; `mockitdown check`; `sio change record <n> --kind revision --summary "…"`; `sio change apply <n> --bump minor --summary "…"` after approval.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-04 Revise a design by editing { #uc-des-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-02](#scr-des-02) | — |

**Serves.** [F-DES-2](../definition/features/design.md#f-des-2-revise-by-editing-and-compare)

**Goal.** Edit a design in place as a draft; the proposal and its generated difference become the issue body.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-05 Compare design revisions { #uc-des-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-02](#scr-des-02) | — |

**Serves.** [F-DES-2](../definition/features/design.md#f-des-2-revise-by-editing-and-compare) · **Satisfies.** F-DES-2.AC1, F-DES-2.AC2, F-DES-2.AC3

**Goal.** See what a proposed design changes against the current one, side by side, overlaid or as a text difference.

**Preconditions.**

1. A draft or a recorded revision of an existing design exists.

**Trigger.** Compare in the Features view, or Opening a revision in the Compare view (⌘3).

**Main success scenario.**

1. The view shows current and proposed side by side with changed elements marked (SCR-DES-02).
2. The designer switches to Overlay or to Text difference (SCR-DES-02).
3. When the current design moved after the draft began, the view shows three columns: base, current and proposed (SCR-DES-02).
4. The designer or the Product Owner steps through the changed elements and comments (DLG-CMN-04).

**Alternatives and exceptions.** _To write._

**Postconditions and record.** Nothing is recorded by looking; comments go to the issue.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `mockitdown render` of both revisions; `vio-docs show <ID> --history`; text difference with `git diff` on the draft folder.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-06 Iterate with the design agent { #uc-des-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-02](#scr-des-02) | — |

**Serves.** [F-DES-2](../definition/features/design.md#f-des-2-revise-by-editing-and-compare)

**Goal.** Give feedback in comments or post a full revision; revisions are numbered.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-07 Confirm or revise suspect designs { #uc-des-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-01](#scr-des-01), [DLG-TRC-01](trace.md#dlg-trc-01) | — |

**Serves.** [F-DES-3](../definition/features/design.md#f-des-3-suspects-and-the-reviewers-report) · **Satisfies.** F-DES-3.AC1, F-DES-3.AC2

**Goal.** After a change request is applied, settle every design it puts in doubt.

**Preconditions.**

1. A definition change was applied and designs cite the changed items.

**Trigger.** A suspect badge on a feature in the Features view, or a row in the Inbox (SCR-SHELL-06).

**Main success scenario.**

1. The Features view lists suspect designs with the item each cites and what changed (SCR-DES-01).
2. For each, the designer clicks Confirm still holds (DLG-TRC-01) or Revise, which opens a draft with the compare (SCR-DES-02).
3. Confirming records the confirmation; the suspect mark leaves the design (DLG-TRC-01).

**Alternatives and exceptions.**

- **2a** the designer is unsure → Ask the ux-designer agent opens the Prompt view with the changed item cited.

**Postconditions and record.** Each suspect is repinned (confirmed) or revised through a change; none remains suspect.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `vio-docs suspects --tier design`; `vio-docs repin <ID> --tier design` to confirm; revise by `vio-docs draft <ID>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-08 Set consumers of a design { #uc-des-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-04](#scr-des-04) | — |

**Serves.** [F-DES-1](../definition/features/design.md#f-des-1-design-feature-by-feature-in-mockitdown)

**Goal.** Say which products consume a design; suites inherit through includes.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-09 Approve a design { #uc-des-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DES-03](#scr-des-03), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-ARC-1](../definition/features/architect.md#f-arc-1-give-the-verdict-and-allocation) · **Satisfies.** F-ARC-1.AC3

**Goal.** Decide the design gate after the architect's verdict has marked the design ready.

**Preconditions.**

1. A design issue is at `ready` with a feasible architect verdict.

**Trigger.** A row "Approve design" in the Inbox, owned by SpecItOut (SCR-SHELL-06).

**Main success scenario.**

1. The gate sheet opens with the design's comparison, the verdict, the reviewer's report and the checks (DLG-GATE-01).
2. The Product Owner decides Approve or Send back with a reason (DLG-GATE-01).

**Alternatives and exceptions.**

- **1a** the verdict is missing → the sheet says "Waiting for the architect's verdict" and cannot approve.

**Postconditions and record.** The issue is `approved` with the actor; applying the change raises the design version.

**Gate.** Product Owner, after the architect's verdict; agents never approve.

**Without the app.** `sio issues label <id> --set approved` is made by a person from the gate; then `sio change apply <n> --bump minor --summary "…"`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-10 Review the UX reviewer's report { #uc-des-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-03](#scr-des-03) | — |

**Serves.** [F-DES-3](../definition/features/design.md#f-des-3-suspects-and-the-reviewers-report)

**Goal.** Read the reviewer agent's findings on a design and resolve them.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-11 Refine a feature's draft use cases { #uc-des-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-01](#scr-des-01) | — |

**Serves.** [F-DES-1](../definition/features/design.md#f-des-1-design-feature-by-feature-in-mockitdown)

**Goal.** Take the use cases drafted with the feature and finish them with flows and screens; they are approved with the design.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-12 Propose the owner of a shared UI component { #uc-des-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-04](#scr-des-04) | — |

**Serves.** [F-DES-1](../definition/features/design.md#f-des-1-design-feature-by-feature-in-mockitdown)

**Goal.** Say whether a component design belongs to a library or an app; the architect's allocation confirms it.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DES-13 Request a UI developer consult { #uc-des-13 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-DES-03](#scr-des-03) | — |

**Serves.** [F-DES-3](../definition/features/design.md#f-des-3-suspects-and-the-reviewers-report)

**Goal.** Optionally check that the component structure maps onto the framework's real components; advisory, never a gate.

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



## Screens and dialogs

### DLG-DES-01 New design { #dlg-des-01 }

**Kind:** Sheet · **Use cases:** [UC-DES-02](#uc-des-02) · **Status:** stub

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

- entry: see the use cases that name DLG-DES-01

### DLG-DES-02 Open in MockItOut { #dlg-des-02 }

**Kind:** Panel · **Use cases:** [UC-DES-03](#uc-des-03) · **Status:** stub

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

- entry: see the use cases that name DLG-DES-02

### SCR-DES-01 Feature design workspace { #scr-des-01 }

**Kind:** View · **Use cases:** [UC-DES-01](#uc-des-01), [UC-DES-03](#uc-des-03), [UC-DES-07](#uc-des-07), [UC-DES-11](#uc-des-11) · **Status:** draft

**Purpose.** The feature's criteria, designs and pending issues together, with a way into each design.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature design workspace", id: "SCR-DES-01", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Features", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  HStack(alignment: .top, spacing: 12) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Features").font(.headline)
      List {
        Row("F-12 Call times per department", subtitle: "2 designs · 1 pending").selected()
        Row("F-14 Crew availability", subtitle: "1 design · suspect")
        Row("F-15 Shot list import", subtitle: "no design yet")
      }
    }
    .frame(width: 260).id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 8) {
      HStack { Text("F-12 Call times per department").font(.title3); Spacer(); Button("New design…", systemImage: "plus") }
      Text("Acceptance criteria").font(.caption).foregroundStyle(.secondary)
      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).id("E2").callout(2, alignment: .topTrailing)
      Text("Designs").font(.headline)
      List {
        Row("SCR-CALL-01 Call time editor", subtitle: "approved · 0.3.1")
        Row("SCR-CALL-02 Department list", subtitle: "draft by you · compare").selected()
      }
      .id("E3").callout(3, alignment: .topTrailing)
      Text("Pending design issues").font(.headline)
      Row("#57 Show affected crew when a call time changes", subtitle: "ready · ux-designer agent")
        .id("E4").callout(4, alignment: .topTrailing)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("SCR-CALL-02").font(.headline)
    Pill(text: "draft", tint: "#f08c00")
    Text("Open in Canvas, Prompt or Source").font(.caption)
    Button("Open on the canvas").buttonStyle(.borderedProminent)
    Button("Compare with current")
  }
  .padding(10).frame(width: 260).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57", "Terminal"], lines: ["⏺ drafting SCR-CALL-02 from #57", "⏺ mockitdown check → 0 errors"])
}
```

**States.**

- state suspect: a design cites a changed item → a mark with the item and Confirm or Revise (DLG-TRC-01)
- state draft by another session: → the owner is named; the item opens read-only (PAT-2)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Features | features of the definition with the count of designs and pending issues | one feature selected at a time; a suspect badge when a design is suspect |
| Criteria | the selected feature's acceptance criteria | read-only |
| Designs | the feature's design items with maturity and version | a draft shows the owner; Compare opens SCR-DES-02; double-click opens the Canvas view |
| Pending issues | design issues at ready for the feature | click opens the issue; New design… files a new one (DLG-DES-01) |
| Item inspector | the selected design, its draft state, and the three ways to open it | Open on the canvas, Prompt or Source; Compare with current |

</div>

**Entry and exit.**

- entry: ⌘1, the item's deep link `mockitout://open?project=…&id=…&issue=…` or Open in MockItOut (DLG-DES-02)
- Edits are drafts; Submit change records a change on the issue (`sio change start|record|apply`)

### SCR-DES-02 Revision compare { #scr-des-02 }

**Kind:** View · **Use cases:** [UC-DES-04](#uc-des-04), [UC-DES-05](#uc-des-05), [UC-DES-06](#uc-des-06) · **Status:** draft

**Purpose.** Current and proposed designs compared side by side, overlaid or as text; a moved base shows a three-way compare.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Revision compare", id: "SCR-DES-02", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Compare", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("SCR-CALL-02 Department list").font(.title3)
      Pill(text: "revision 2", tint: "#7048e8")
      Spacer()
      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).id("E1").callout(1, alignment: .topTrailing)
    }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Current 0.3.1").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30"); Row("Grip · 07:00") }
      }
      VStack(alignment: .leading, spacing: 4) {
        Text("Proposed").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30").selected(); Row("Grip · 07:00"); Row("Affected crew: 6", subtitle: "new element").background("#d3f9d8") }
      }
    }
    .id("E2").callout(2, alignment: .topTrailing)
    Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3").callout(3, alignment: .topTrailing)
    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changes").font(.headline)
    Text("1 added · 0 removed · 0 moved").font(.caption)
    Text("Revisions").font(.headline)
    Row("Revision 2", subtitle: "from the agent"); Row("Revision 1", subtitle: "you")
  }
  .padding(10).frame(width: 260).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57"], lines: ["⏺ posted revision 2 to #57"])
}
```

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Mode | side by side, overlay or text difference | one at a time; the choice is remembered |
| Compared designs | the current and the proposed design rendered from mockitdown | changed elements are marked; selecting one shows its clauses |
| Base moved | notice that the current design changed after the draft began | switches to three columns: base, current, proposed |
| Submit change | records the draft as a change on its issue | disabled until the check passes; the designer cannot approve |
| Revisions | numbered revisions and the changed counts | selecting one compares it |

</div>

**Entry and exit.**

- entry: Compare with current in the Features view, or ⌘3
- Comments go to the issue (DLG-CMN-04)

### SCR-DES-03 Design detail with feasibility review { #scr-des-03 }

**Kind:** View · **Use cases:** [UC-DES-09](#uc-des-09), [UC-DES-10](#uc-des-10), [UC-DES-13](#uc-des-13) · **Status:** stub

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

- entry: see the use cases that name SCR-DES-03

### SCR-DES-04 Consumers { #scr-des-04 }

**Kind:** View · **Use cases:** [UC-DES-08](#uc-des-08), [UC-DES-12](#uc-des-12) · **Status:** stub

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

- entry: see the use cases that name SCR-DES-04

## UX requirements

### UXR-DES-001 A design change is shown against the current design { #uxr-des-001 }

Review by comparing.

| | Statement |
|---|---|
| C1 | A draft or revised design MUST be shown as a comparison against the current design wherever it is submitted or reviewed. |
| C2 | The comparison MUST be the first thing seen when a revision opens. |
| V1 | Open a revision from every entry point; the comparison is shown first. |
