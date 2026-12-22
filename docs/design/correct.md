# Correct

**App:** BuildItOut · **Stage:** Correct · **Personas:** 

## Use cases

### UC-COR-01 Triage a bug { #uc-cor-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | issue-reviewer agent | — | [SCR-COR-01](#scr-cor-01), [DLG-SESS-01](sessions.md#dlg-sess-01) | [FL-COR-01](#fl-cor-01) |

**Serves.** [F-COR-1](../definition/features/correct.md#f-cor-1-triage-and-diagnose-bugs-to-the-layer-at-fault) · **Satisfies.** F-COR-1.AC1

**Goal.** Confirm a bug, set its priority and assign it to a work item, or reject it, so that it is ready to diagnose.

**Preconditions.**

1. A bug is at triage.

**Trigger.** The person opens Bugs (⌘5) or the inbox row 'Triage #58' (SCR-SHELL-06).

**Main success scenario.**

1. Bugs lists bugs by label: triage, diagnosed, spec-gap and ready, each with priority, age and the item or session that found it (SCR-COR-01).
2. The person selects a bug at triage; the detail shows the report, the inherited trace as chips, the evidence and the item's steps (SCR-COR-01).
3. The person may click Triage with agent; the issue-reviewer agent reviews the bug in a session and proposes duplicates and a priority (DLG-SESS-01).
4. The person sets the priority and the work item, and clicks Confirm; the bug stays at triage and its next action becomes Diagnose.
5. Alternatively the person clicks Reject… and gives a reason; the bug is closed as not planned.

**Alternatives and exceptions.**

- **3a** a duplicate is proposed → the person may link it and close this bug as not planned with the link.
- **4a** the bug has no work item (found outside any item) → the work item is left empty; diagnosis assigns it (F-TEST-2.AC2).
- **4b** the bug holds an active queue entry → edits are refused and the reason names the run (F-IMPL-1.AC7).

**Postconditions and record.** Priority and links are set under the person's actor; a rejection is a close with reason not_planned and a comment.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio issues list --type bug --label triage`, `sio issues edit <n> --priority high --link …`, `sio issues close <n> --reason not_planned`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-COR-02 Record a diagnosis { #uc-cor-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | agent | — | [SCR-COR-01](#scr-cor-01), [DLG-COR-01](#dlg-cor-01) | [FL-COR-01](#fl-cor-01) |

**Serves.** [F-COR-1](../definition/features/correct.md#f-cor-1-triage-and-diagnose-bugs-to-the-layer-at-fault) · **Satisfies.** F-COR-1.AC2, F-COR-1.AC3

**Goal.** Name the layer at fault for a bug, with the analysis and the requirements involved, so that the right place is corrected.

**Preconditions.**

1. A bug is confirmed and at triage.

**Trigger.** The person clicks Diagnose… on the bug (SCR-COR-01).

**Main success scenario.**

1. The sheet opens (DLG-COR-01) with five choices for the layer at fault: code, specification, architecture, design, definition; and the bug's trace.
2. The person may click Suggest; an agent drafts a layer and analysis from the trace and the code, marked as a draft.
3. The person writes the analysis and picks the requirements the bug violates or exposes with the requirement picker.
4. Record diagnosis is enabled when a layer, an analysis and at least one requirement are present.
5. For the code layer the person clicks Record diagnosis; the app adds the analysis as a comment and sets the label diagnosed.
6. The bug's next action becomes Make ready; when the person makes it ready it joins the queue as an implementation issue (SCR-IMPL-01).
7. For any other layer the app adds the analysis as a comment and the bug's next action becomes Raise correction (UC-COR-03).

**Alternatives and exceptions.**

- **4a** no requirement is chosen → the button is disabled and the hover says 'Cite the requirement involved'.
- **1a** the project has no tier for a layer (no design tier) → that layer is disabled with the reason.
- **5a** the label changed meanwhile (someone else diagnosed it) → the sheet shows their diagnosis and the person decides whether to replace it (PAT-9).

**Postconditions and record.** An analysis comment and the layer on the bug; label diagnosed for the code layer. The spec references of the bug include the chosen requirements.

**Gate.** A diagnosis is the developer's decision; an agent's suggestion is only a draft until the person records it.

**Without the app.** `sio issues edit <n> --spec-ref R-…`, `sio issues comment <n> --body-file analysis.md`, `sio issues label <n> --set diagnosed`; `sio correct file` for an upstream layer.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-COR-03 Raise an upstream correction { #uc-cor-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-COR-01](#scr-cor-01) | [FL-COR-01](#fl-cor-01) |

**Serves.** [F-COR-2](../definition/features/correct.md#f-cor-2-approve-fixes-and-raise-upstream-corrections) · **Satisfies.** F-COR-2.AC1, F-COR-2.AC2

**Goal.** When the cause is upstream, file the correction on that layer before the fix; the bug waits at spec-gap.

**Preconditions.** _To write._

**Trigger.** The person clicks Raise correction… on a bug diagnosed to a layer above the code (SCR-COR-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-COR-04 Approve a fix { #uc-cor-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-COR-01](#scr-cor-01), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-COR-01](#fl-cor-01) |

**Serves.** [F-COR-2](../definition/features/correct.md#f-cor-2-approve-fixes-and-raise-upstream-corrections) · **Satisfies.** F-COR-2.AC3

**Goal.** Approve the fix and its regression item.

**Preconditions.** _To write._

**Trigger.** The person opens the fix in review and clicks Approve fix… (SCR-COR-01, DLG-GATE-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-COR-01 A bug from triage to a verified fix { #fl-cor-01 }

Use case [UC-TEST-03](test.md#uc-test-03), [UC-COR-01](#uc-cor-01), [UC-COR-02](#uc-cor-02), [UC-COR-03](#uc-cor-03), [UC-COR-04](#uc-cor-04) · screens [DLG-TEST-01](test.md#dlg-test-01), [SCR-TEST-02](test.md#scr-test-02), [SCR-COR-01](#scr-cor-01), [DLG-SESS-01](sessions.md#dlg-sess-01), [DLG-COR-01](#dlg-cor-01), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Bug filed at triage"])
  N2["Triage: confirm, priority, work item"]
  N3["Record diagnosis: layer at fault"]
  N4{"Is the code the layer at fault?"}
  N5["Raise upstream correction; bug waits at spec-gap"]
  N6[["Correction approved upstream"]]:::gate
  N7["Correction applied; bug returns to diagnosed"]
  N9["Make ready; fix joins the queue"]
  N10["Fix implemented; issue in-review"]:::agent
  N11[["Approve the fix"]]:::gate
  N12["Add regression item and run it"]
  N13(["Bug verified and closed"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 -- "yes" --> N9
  N4 -- "no" --> N5
  N5 --> N6
  N6 --> N7
  N7 --> N9
  N9 --> N10
  N10 --> N11
  N11 --> N12
  N12 --> N13
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The same bug follows two routes: straight to a code fix, or through the layer that was wrong.

## Screens and dialogs

### DLG-COR-01 Diagnosis { #dlg-cor-01 }

**Kind:** Sheet · **Use cases:** [UC-COR-02](#uc-cor-02) · **Status:** draft

**Purpose.** Naming the layer comes before any fix.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Diagnosis — BuildItOut", id: "DLG-COR-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Diagnose").font(.headline); IDChip(id: "#58") }
  VStack(alignment: .leading, spacing: 4) {
    Text("Layer at fault").font(.subheadline)
    RadioGroup("Layer", selection: "code") {
      RadioButton("Code: the specification is right and the code is wrong")
      RadioButton("Specification: the requirement is wrong or missing")
      RadioButton("Architecture")
      RadioButton("Design")
      RadioButton("Definition")
    }
  }.id("E1").callout(1, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    HStack { Text("Analysis").font(.subheadline); Spacer(); Button("Suggest", systemImage: "sparkles") }
    TextField("Analysis", text: "CallTimeGrid.rowFor(department:) drops a nil call time when the show is decoded; R-CAL-004 requires a call time to survive reopening.").frame(height: 64)
  }.id("E2").callout(2, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Text("Requirements involved").font(.subheadline)
    HStack { IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Button("Add…") }
  }.id("E3").callout(3, alignment: .topTrailing)
  HStack {
    Spacer()
    Button("Cancel")
    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

**States.**

- state changed: the bug's label changed meanwhile → the sheet shows the other diagnosis and asks whether to replace it

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Layer at fault | five choices: code, specification, architecture, design, definition | exactly one; a layer the project has no tier for is disabled with the reason |
| Analysis | a text field, with Suggest | Suggest has an agent draft layer and analysis, marked as a draft |
| Requirements | a picker of requirements the bug violates or exposes | at least one is required; chosen ones are chips |
| Record diagnosis | the primary button | for code adds the analysis and sets diagnosed; for another layer adds the analysis and leaves the bug at triage for the correction |

</div>

**Entry and exit.**

- entry: Diagnose… on a bug at triage (SCR-COR-01); ⌘↩ records when enabled; Esc cancels and keeps the draft

### SCR-COR-01 Bug triage and diagnosis { #scr-cor-01 }

**Kind:** View · **Use cases:** [UC-TEST-03](test.md#uc-test-03), [UC-TEST-06](test.md#uc-test-06), [UC-COR-01](#uc-cor-01), [UC-COR-02](#uc-cor-02), [UC-COR-03](#uc-cor-03), [UC-COR-04](#uc-cor-04) · **Status:** draft

**Purpose.** The developer's bug desk: triage, name the layer, and keep the trace to the end.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Bug triage and diagnosis — BuildItOut", id: "SCR-COR-01", device: .desktop, chrome: "macos")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Bugs", role: "Developer", selection: "CallSheet-macOS") content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Bugs").font(.headline)
      List {
        Section("triage · 2") {
          Row("#58 Camera call time blank after reopen", subtitle: "high · found by V-7 · 3 h").selected()
          Row("#62 Crew photo upload fails", subtitle: "medium · exploratory · 1 day")
        }
        Section("diagnosed · 1") { Row("#55 Roster import drops last row", subtitle: "high · code") }
        Section("spec-gap · 1") { Row("#49 Overtime rule ambiguous", subtitle: "medium · specification") }
      }
    }.padding(10).frame(width: 300).id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "#58"); Text("Camera call time blank after reopen").font(.title3); Pill(text: "triage", tint: "#868e96") }
      HStack { IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2") }
      Text("Entering 07:30 for Camera and reopening the show leaves the Camera call time blank. Grip keeps 09:00.").font(.callout)
      HStack { Chip("reopen-camera-blank.png"); Chip("run-0412.log") }
    }.padding(10).frame(maxWidth: .infinity).id("E2").callout(2, alignment: .topTrailing)
  }
} inspector: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Triage").font(.headline)
      LabeledContent("Priority", value: "high")
      LabeledContent("Work item", value: "F-12")
      HStack { Button("Confirm").buttonStyle(.borderedProminent); Button("Reject…"); Button("Triage with agent") }
    }.id("E3").callout(3, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Diagnosis").font(.headline)
      Text("None yet.").font(.caption).foregroundStyle(.secondary)
    }.id("E4").callout(4, alignment: .topTrailing)
    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

**States.**

- state empty: no open bugs → 'No bugs to triage'
- state spec-gap: the bug waits for a correction → E4 shows the correction and its state; the next action is 'Waiting for correction'

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Bug list | bugs of the project grouped by label: triage, diagnosed, spec-gap, ready | row shows number, title, priority, age and the item that found it; the bug that needs the person is first |
| Bug detail | the bug's report, evidence and inherited trace | trace chips open the item, requirement and test case; the evidence opens full size |
| Triage controls | priority and work item of the selected bug | Confirm and Reject…; a bug found outside any item may keep the work item empty |
| Diagnosis | the recorded layer, analysis and requirements, or an empty state | shows layer pill and the correction chip when one was filed |
| Next action | derived from the bug's label | Triage with agent, Diagnose…, Raise correction…, Make ready or Approve fix… |

</div>

**Entry and exit.**

- entry: Bugs in the view picker (⌘5), or the inbox row 'Triage bug' (APP-7)
- Diagnose… opens DLG-COR-01; Approve fix… opens DLG-GATE-01

## UX requirements


