# Verify

**App:** BuildItOut · **Stage:** Test · **Personas:** 

## Use cases

### UC-TEST-01 Run a verification item { #uc-test-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-QA | tester agent | — | [SCR-TEST-01](#scr-test-01), [SCR-TEST-02](#scr-test-02), [DLG-SESS-01](sessions.md#dlg-sess-01) | — |

**Serves.** [F-TEST-1](../definition/features/test.md#f-test-1-run-verification-items-with-evidence) · **Satisfies.** F-TEST-1.AC1

**Goal.** Follow a verification item's steps against the build and record what happened, with evidence.

**Preconditions.**

1. The work item is verified by its issues and has verification items; a build of it can be run.
2. The person acts as QA Tester.

**Trigger.** The person opens Verify (⌘4), or the inbox row 'Run item V-7' (SCR-SHELL-06).

**Main success scenario.**

1. The list shows the work item's verification items with their requirement, state and last result (SCR-TEST-01).
2. The person opens an item; the run view shows the numbered steps, the expected result, the requirement and test case it checks and the build under test (SCR-TEST-02).
3. The person follows the steps against the build and ticks each step as done; the ticks are kept locally.
4. The person types what was observed and drops evidence on the item: screenshots, a recording, a log file (SCR-TEST-02).
5. The person chooses Pass or Fail (UC-TEST-02).
6. For an item that is not marked manual-only the person may click Run with agent; the tester agent follows the steps in a session and writes its observation and evidence for the person to confirm (DLG-SESS-01).

**Alternatives and exceptions.**

- **2a** no build of the work item is available → a banner says how to build it and the item shows Blocked; nothing is recorded.
- **6a** the item was added as manual-only → the button is hidden and the reason is shown.
- **4a** the item changed while the person was working (it was replaced) → the run view says so and offers the new item (PAT-9).

**Postconditions and record.** Step ticks, observed text and evidence stay as a draft until a result is recorded (UC-TEST-02).

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio items status --work-item <W>`, run the steps by hand, then `sio items result <item> --outcome pass|fail --observed …`; sdd-verify's tester agent runs steps it can automate. There is no client command to attach evidence files (UXQ-1); they are stored beside the item's documents and named in the observed text.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TEST-02 Pass or fail an item { #uc-test-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-QA | — | — | [SCR-TEST-02](#scr-test-02), [SCR-TEST-01](#scr-test-01), [DLG-TEST-01](#dlg-test-01) | — |

**Serves.** [F-TEST-1](../definition/features/test.md#f-test-1-run-verification-items-with-evidence) · **Satisfies.** F-TEST-1.AC1, F-TEST-1.AC2

**Goal.** Record the result of an item, with the observed text and evidence, so that the work item's readiness is known.

**Preconditions.**

1. A verification item is open in the run view and the tester has typed an observed result (UC-TEST-01).

**Trigger.** The person clicks Pass or Fail in the run view (SCR-TEST-02).

**Main success scenario.**

1. Pass is enabled when the observed text is not empty and at least one piece of evidence is attached; Fail is enabled when the observed text is not empty.
2. The person clicks Pass; the app records the result.
3. The item shows Passed with the build, the alias and the time; the work item's count of passed items updates (SCR-TEST-01).
4. The person clicks Fail; the app asks whether to file a bug; the person clicks 'Fail and file bug…' (DLG-TEST-01, UC-TEST-03).
5. The person may instead click Skip, which asks for a reason and marks the item blocked.

**Alternatives and exceptions.**

- **1a** the item has failed before and no evidence was added since → Pass is disabled and the hover says 'Add new evidence to pass a failed item' (UXR-TEST-001).
- **2a** the build under test is not the one the item was started on → the app shows both and asks which one the result belongs to.
- **2b** the command fails → PAT-5 banner; the draft is kept.

**Postconditions and record.** `sio items result` records the outcome, the observed text and the actor; the item's history lists every result in order.

**Gate.** A result is the tester's, not a gate. Waiving an item is a gate (UC-TEST-07, DLG-GATE-01).

**Without the app.** `sio items result <item> --outcome pass --observed 'text'`; for a failure add `--bug`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TEST-03 File a bug from a failed item { #uc-test-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-QA | — | — | [DLG-TEST-01](#dlg-test-01), [SCR-TEST-02](#scr-test-02), [SCR-COR-01](correct.md#scr-cor-01) | [FL-COR-01](correct.md#fl-cor-01) |

**Serves.** [F-TEST-2](../definition/features/test.md#f-test-2-file-a-bug-that-inherits-the-trace) · **Satisfies.** F-TEST-2.AC1, F-TEST-2.AC3

**Goal.** File a bug that inherits every reference of the failed item and lands at triage for the developer.

**Preconditions.**

1. The tester has recorded a failed observation on an item (UC-TEST-02).

**Trigger.** The person clicks Fail and file bug… in the run view (SCR-TEST-02).

**Main success scenario.**

1. The sheet opens prefilled (DLG-TEST-01): title from the item and the first line of the observation, the steps, the expected and observed results, the evidence, and the inherited references as chips: item, work item, requirement, test case and build.
2. The person edits the title, picks a priority and adds details if needed.
3. The person clicks File bug.
4. The app records the failed result and files the bug in one command, linked to the item.
5. The run view shows Failed with the new bug chip; the developer's Bugs view lists the bug at triage and the inbox shows it to the Developer (SCR-COR-01).

**Alternatives and exceptions.**

- **1a** an open bug already exists for this item → the sheet offers 'Add to #58' as a comment instead of a new bug.
- **4a** the command fails → PAT-5 banner; the result is not recorded half-way and the draft is kept.

**Postconditions and record.** A bug issue of type bug at triage that cites the item, work item, requirement and test case; the item's result is fail with the bug number.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio items result <item> --outcome fail --observed 'text' --bug`; then `sio issues show <bug>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TEST-06 File an exploratory bug { #uc-test-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-QA | issue-reviewer agent | — | [DLG-TEST-01](#dlg-test-01), [SCR-COR-01](correct.md#scr-cor-01) | — |

**Serves.** [F-TEST-2](../definition/features/test.md#f-test-2-file-a-bug-that-inherits-the-trace) · **Satisfies.** F-TEST-2.AC2

**Goal.** File a bug found outside any test item, with an observation and evidence; diagnosis assigns its feature.

**Preconditions.** _To write._

**Trigger.** The person clicks File bug in the Verify view without an item selected (DLG-TEST-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TEST-07 Waive a test item { #uc-test-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-QA | PER-PO | — | [SCR-TEST-01](#scr-test-01), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-TEST-1](../definition/features/test.md#f-test-1-run-verification-items-with-evidence) · **Satisfies.** F-TEST-1.AC3

**Goal.** Waive a verification item (QA lead) with a reason; it is listed in the readiness report.

**Preconditions.** _To write._

**Trigger.** The person clicks Waive… on an item (SCR-TEST-01, DLG-GATE-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows



## Screens and dialogs

### DLG-TEST-01 File bug { #dlg-test-01 }

**Kind:** Sheet · **Use cases:** [UC-TEST-02](#uc-test-02), [UC-TEST-03](#uc-test-03), [UC-TEST-06](#uc-test-06) · **Status:** draft

**Purpose.** The bug is written by the tester once and carries its trace.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "File bug — BuildItOut", id: "DLG-TEST-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("File bug from item V-7").font(.headline)
  HStack(spacing: 8) {
    TextField("Title", text: "Camera call time blank after reopening the show").frame(maxWidth: .infinity)
    Picker("Priority", selection: "high") { Text("critical"); Text("high"); Text("medium"); Text("low") }
  }.id("E1").callout(1, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Text("Report").font(.subheadline)
    Text("Steps: 1 Open the sample show. 2 Enter 07:30 for Camera and 09:00 for Grip. 3 Close and reopen.").font(.caption)
    Text("Expected: Camera 07:30, Grip 09:00.   Observed: Grip shows 09:00, Camera is blank.").font(.caption)
  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
  HStack(spacing: 6) {
    Text("Inherits").font(.caption).foregroundStyle(.secondary)
    IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("build 0.9.2").font(.caption)
  }.id("E3").callout(3, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Checkbox("reopen-camera-blank.png · 212 KB", isOn: true)
    Checkbox("run-0412.log · 4 KB", isOn: true)
  }.id("E4").callout(4, alignment: .topTrailing)
  HStack {
    Text("Lands at triage for the Developer").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel")
    Button("File bug").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

**States.**

- state existing: an open bug exists for the item → the sheet offers 'Add to #58' instead

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Title and priority | prefilled from the item and the first line of the observation | editable |
| Report | steps, expected and observed results | prefilled from the item and the run; editable |
| Inherited references | item, work item, requirement, test case and build | chips, not editable; absent for an exploratory bug |
| Evidence | the run's evidence | each file can be unticked |
| File bug | the primary button | records the failed result and files the bug at triage in one step |

</div>

**Entry and exit.**

- entry: Fail and file bug… in the run view (SCR-TEST-02), or File bug in Verify without an item; ⌘↩ files; Esc cancels

### SCR-TEST-01 Test items { #scr-test-01 }

**Kind:** View · **Use cases:** [UC-TEST-01](#uc-test-01), [UC-TEST-02](#uc-test-02), [UC-TEST-07](#uc-test-07) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Items | `sio items status` of the work item | state, requirement and last result of each verification item |

</div>

**Entry and exit.**

- entry: Verify in the view picker (⌘4)

### SCR-TEST-02 Item run { #scr-test-02 }

**Kind:** View · **Use cases:** [UC-DEL-08](deliver.md#uc-del-08), [UC-TEST-01](#uc-test-01), [UC-TEST-02](#uc-test-02), [UC-TEST-03](#uc-test-03) · **Status:** draft

**Purpose.** A tester's page: steps in, observation and evidence out, one decision.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Item run — BuildItOut", id: "SCR-TEST-02", device: .desktop, chrome: "macos")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS") content: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 4) {
      HStack { IDChip(id: "V-7"); Text("Call time shown per department").font(.title3); Pill(text: "open", tint: "#868e96") }
      HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("Build 0.9.2 · commit 7c1e90a").font(.caption).foregroundStyle(.secondary) }
    }.id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Steps").font(.headline)
      Checkbox("1  Open CallSheet and the sample show 'Harbor Lights'", isOn: true)
      Checkbox("2  Open the call-time grid", isOn: true)
      Checkbox("3  Enter 07:30 for Camera and 09:00 for Grip")
      Checkbox("4  Close and reopen the show")
      Checkbox("5  Read the call time of each department")
    }.id("E2").callout(2, alignment: .topTrailing)
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Expected").font(.headline)
        Text("Camera 07:30, Grip 09:00, other departments unchanged.").font(.callout)
      }.frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 4) {
        Text("Observed").font(.headline)
        TextField("What happened", text: "Grip shows 09:00, Camera is blank after reopening.")
      }.frame(maxWidth: .infinity)
    }.id("E3").callout(3, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 4) {
      Text("Evidence").font(.headline)
      HStack { Chip("reopen-camera-blank.png · 212 KB"); Chip("run-0412.log · 4 KB") }
      Text("Drop files here or paste a screenshot").font(.caption).foregroundStyle(.secondary).padding(8).border(.separator).cornerRadius(6)
    }.id("E4").callout(4, alignment: .topTrailing)
    HStack(spacing: 8) {
      Button("Pass")
      Button("Fail and file bug…").buttonStyle(.borderedProminent)
      Button("Skip")
      Spacer()
      Button("Run with agent", systemImage: "sparkles")
    }.id("E5").callout(5, alignment: .topTrailing)
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

**States.**

- state no build: no build of the work item is available → banner with how to build it; the item is Blocked
- state replaced: the item was replaced while open → banner with the new item (PAT-9)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Item header | the verification item: ID, title, work item, requirement, test case and state | the build under test is shown with its commit |
| Steps | the item's numbered steps | each can be ticked as done; ticks are kept as a local draft |
| Expected and observed | the item's expected result and the person's observed text | observed is a text field; both are recorded with the result |
| Evidence | files attached to this run | drop files, paste screenshots; each shows name, size and a preview; a failed item shows the evidence of earlier runs separately |
| Result | Pass, Fail and Skip | Pass needs observed text and evidence; Pass on a failed item needs new evidence; Fail opens the bug sheet (DLG-TEST-01) |

</div>

**Entry and exit.**

- entry: Return on an item in Test items (SCR-TEST-01), or the inbox row 'Run item' (APP-7)
- ⌘↩ records the chosen result; Run with agent starts the tester agent for items that are not manual-only (DLG-SESS-01)

## UX requirements

### UXR-TEST-001 A failed item is not passed without new evidence { #uxr-test-001 }

A fail that is quietly turned to pass hides the bug it found.

| | Statement |
|---|---|
| C1 | The app MUST NOT record Pass on an item whose last result is fail unless evidence was added after that result. |
| C2 | When Pass is disabled for this reason the control MUST say so in its hover text and to assistive technology. |
| C3 | Evidence of earlier runs MUST remain visible and MUST NOT count as new evidence. |
| V1 | Fail an item, reopen it, and try to pass it without evidence; Pass is disabled with the reason. |
| V2 | Attach a file and Pass becomes enabled. |
