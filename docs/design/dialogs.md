# Gates and common dialogs

**App:** Shared kit · every app shows these sheets for the gates and actions it owns.

## Gate decisions

### UC-GATE-01 Decide a gate { #uc-gate-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [DLG-GATE-01](#dlg-gate-01), [SCR-SHELL-04](shell.md#scr-shell-04) | [FL-GATE-01](#fl-gate-01) |

**Serves.** [F-GEN-1](../definition/features/general.md#f-gen-1-decisions-belong-to-people) · **Satisfies.** F-GEN-1.AC1, F-GEN-1.AC5, F-NAV-1.AC2

**Goal.** Approve, send back or reject one item with its evidence in front of me, knowing what the decision changes, and have it recorded as mine.

**Preconditions.**

1. An item waits at a gate that belongs to the acting role (PAT-1); the evidence exists; the app opening the sheet owns the gate.

**Trigger.** The person chooses Decide… (⌘↩) on an inbox row, on an item, or in the owning view.

**Main success scenario.**

1. The gate sheet opens with the item, the gate's name and the acting role (DLG-GATE-01).
2. The evidence is shown first: the item's text or diff against the approved base, the report or checks, and the author (an agent or a person).
3. The consequences are listed: what becomes approved, which suspects will be raised, which queue entries or downstream issues change.
4. The person chooses Approve, Request changes (a comment is required) or Reject (a reason is required) (⌘↩, ⌥⌘↩, ⌘⌫).
5. The sheet records the decision, closes, and shows the result in a banner naming what happened; when more gates are chained, it continues with the next step (UC-NAV-08).

**Alternatives and exceptions.**

- **2a** evidence missing → Approve is not offered; the sheet says what is missing and how to produce it.
- **2b** the item's hash differs from the evidence the person was shown (changed meanwhile) → the sheet reloads the evidence and the person decides again (PAT-9).
- **4a** the person holds no role for this gate → the sheet opens read-only with the evidence and names the role that decides.
- **5a** recording fails (the command, a signature or a conflict) → the decision is not made; the sheet names the failed command with Retry and Show log (DLG-CMN-04).

**Postconditions and record.** The decision is written to the item with the person's alias, the acting role, the time and the evidence hash (`--actor human:<alias>`); an approval is bound to that hash; the row leaves every app's inbox.

**Gate.** The decision belongs to the gate of the item's stage; an agent's command can never set approved (UXR-GEN-003); decisions are not undone, only reversed by a new decision (UXR-GEN-006).

**Without the app.** `sio issues label <n> --set approved --actor human:<alias>` (request changes: `sio issues comment <n> …` then `sio issues label <n> --set feedback-provided`; reject: `sio issues close <n> --reason not_planned`), then the stage's apply step (`sio change apply`, `vio-docs release`).

**UX requirements.** _To link._ · **Sources.** _To cite._

### FL-GATE-01 Decide a gate { #fl-gate-01 }

Use case [UC-GATE-01](#uc-gate-01), [UC-NAV-08](navigation.md#uc-nav-08) · screens [DLG-GATE-01](#dlg-gate-01), [SCR-SHELL-04](shell.md#scr-shell-04), [SCR-SHELL-06](shell.md#scr-shell-06)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Open the gate sheet"])
  N2{"Is the evidence present?"}
  N3(["Approve is not offered; the sheet says what to produce"]):::done
  N4{"Is the evidence hash still current?"}
  N5["Reload the evidence; show Changed meanwhile"]
  N6[["Approve, Request changes or Reject (reason)"]]:::gate
  N7{"Did the recording succeed?"}
  N8["Name the failed command; Retry or Show log"]
  N9{"Does the next gate fall to the same person and follow from this one?"}
  N10["Continue with the next numbered step"]
  N11(["Decision recorded with person and role"]):::done
  N1 --> N2
  N2 -- "yes" --> N4
  N2 -- "no" --> N3
  N4 -- "yes" --> N6
  N4 -- "no" --> N5
  N5 --> N2
  N6 --> N7
  N7 -- "yes" --> N9
  N7 -- "no" --> N8
  N8 --> N6
  N9 -- "yes" --> N10
  N9 -- "no" --> N11
  N10 --> N2
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The decision on one gate and the chain of gates in one sitting. Each step is recorded on its own.

### DLG-GATE-01 Gate decision { #dlg-gate-01 }

**Kind:** Sheet · **Use cases:** every gate of every app, [UC-NAV-02](navigation.md#uc-nav-02), [UC-NAV-08](navigation.md#uc-nav-08), [UC-GATE-01](#uc-gate-01), [UC-INIT-01](initialize.md#uc-init-01), [UC-INIT-03](initialize.md#uc-init-03), [UC-DEF-04](define.md#uc-def-04), [UC-DEF-05](define.md#uc-def-05), [UC-DEF-07](define.md#uc-def-07), [UC-DEF-16](define.md#uc-def-16), [UC-DEF-18](define.md#uc-def-18), [UC-SPEC-04](specify.md#uc-spec-04), [UC-DEL-03](deliver.md#uc-del-03), [UC-DEL-09](deliver.md#uc-del-09), [UC-DES-09](design.md#uc-des-09), [UC-ARC-12](architect.md#uc-arc-12), [UC-ARC-15](architect.md#uc-arc-15), [UC-REV-06](review.md#uc-rev-06), [UC-REV-08](review.md#uc-rev-08), [UC-TEST-07](test.md#uc-test-07), [UC-COR-04](correct.md#uc-cor-04) · **Status:** draft

**Purpose.** The same sheet decides every gate in the lifecycle. A person sees the evidence, reads what the decision will change, and decides in a named role; the sheet never decides anything on its own.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", id: "DLG-GATE-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Define gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("Step 1 of 2").font(.caption).foregroundStyle(.secondary) }.id("E1").callout(1, alignment: .topTrailing)
  Text("Written by agent definition-author · reviewed by definition-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Diff against 0.4.0: 1 feature added, 3 acceptance criteria").font(.caption)
    Text("Review report: 4 checks passed, 0 findings").font(.caption)
    Text("Bound to hash 3e07e97d44d5").font(.caption).foregroundStyle(.secondary)
    Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus")
  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· make F-12 defined and raise 2 suspects on designs").font(.caption)
    Text("· queue the design of F-12 for the designer").font(.caption)
    Text("· move the definition from 0.4.0 to 0.5.0 when released").font(.caption)
  }.id("E3").callout(3, alignment: .topTrailing)
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner"); Text("Reviewer") }.labelsHidden().id("E4").callout(4, alignment: .topTrailing) }
  HStack(spacing: 6) { Text("Then:").font(.caption); Pill(text: "1 Define", tint: "#7048e8"); Pill(text: "2 Change request F-9.CR-1", tint: "#868e96"); Button("Stop here") }.id("E5").callout(5, alignment: .topTrailing)
  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 48).id("E6").callout(6, alignment: .topTrailing)
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent) }.id("E7").callout(7, alignment: .topTrailing).ref("F-GEN-1.AC1")
}
.padding(16).frame(width: 600)
```

**States.**

- state evidence missing: no report or checks yet → Approve is not offered; the sheet states what is missing and the command or agent that produces it
- state changed meanwhile: the item's hash differs from the one shown → the evidence reloads, a strip "Changed meanwhile" names what changed and the person decides again (PAT-9)
- state read-only: the person holds no role for this gate → the evidence is shown and the sheet names the role that decides; no decision controls
- state recording: the decision is being written → controls locked with a progress line
- state failed: recording failed (command, signature or conflict) → no decision is made; a banner names the failed command with Retry and Show log (DLG-CMN-04)
- state done: the decision is recorded → a line with what happened; if a step follows, the sheet moves to it, otherwise it closes

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Gate header | the gate's name (Define, Design, Specification change set, Review, Acceptance, Release, Waive…), the item's ID chip and title, and its author (agent or person) | read-only |
| Evidence | the item's text or its diff against the approved base, the report, the checks that ran and their results | read-only; ⌘D opens the diff in full; Tab walks the evidence; the hash shown is the one the decision will be bound to |
| Consequences | what the decision changes: what becomes approved, the suspects raised, the queue entries or issues that change, the version that will move | read-only list in plain words, one line each |
| Acting role | the role the decision is recorded in | a pop-up of the roles held that own this gate; fixed when only one |
| Chain | the gates that follow for the same person, as numbered steps with the current one marked (UC-NAV-08) | read-only; Stop here closes the sheet and leaves the remaining gates in the Inbox; absent when no gate follows |
| Comment and reason | text | required for Request changes (the feedback) and Reject (the reason); optional for Approve; may include chips |
| Decision controls | Approve, Request changes, Reject, Cancel | Approve is the primary action (⌘↩) and is unavailable until evidence is present, with the missing evidence named; Request changes ⌥⌘↩; Reject ⌘⌫; Esc cancels |

</div>

**Entry and exit.**

- entry: Decide… on an Inbox row or an item (⌘↩, UC-NAV-02, UC-GATE-01); the owning view of any gate; a notification
- Approve ⌘↩, Request changes ⌥⌘↩, Reject ⌘⌫, Cancel Esc; the keyboard alone completes the gate (UXR-GEN-018)
- chained steps: only gates already waiting on the same person, with their evidence present, are chained — never a gate whose work has not happened yet; after each decision the next step opens with its own evidence and its own record (FL-GATE-01)
- no decision can be undone; a reversal is a new decision, which the sheet names in its consequences when the item was decided before



## Common dialogs

### DLG-CMN-02 Comment and reply { #dlg-cmn-02 }

**Kind:** Popover · **Use cases:** [UC-DEF-03](define.md#uc-def-03), [UC-DEF-09](define.md#uc-def-09), [UC-DEL-08](deliver.md#uc-del-08), [UC-REV-03](review.md#uc-rev-03) · **Status:** draft

**Purpose.** One comment composer for every comment and reply, so feedback to an agent and notes to people look the same and are told apart by one control.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Comment and reply", id: "DLG-CMN-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack { Text("Comments on").font(.caption); IDChip(id: "F-12.AC2") }
  VStack(alignment: .leading, spacing: 4) {
    Text("ana as Product Owner · 2 days ago").font(.caption).foregroundStyle(.secondary)
    Text("Does this apply to day players?").font(.callout)
    Text("   agent definition-author · 2 days ago").font(.caption).foregroundStyle(.secondary)
    Text("   Yes; added AC4 for day players.").font(.callout)
  }.id("E1").callout(1, alignment: .topTrailing)
  TextEditor(text: "Reply…").frame(height: 54).id("E2").callout(2, alignment: .topTrailing)
  HStack {
    SegmentedControl(items: ["Feedback to agent", "Comment"], selected: 1).id("E3").callout(3, alignment: .topTrailing)
    Spacer(); Button("Cancel"); Button("Send  ⌘↩").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
  }
}
.padding(12).frame(width: 440)
```

**States.**

- state empty: no comments → "No comments yet" and the composer
- state failed: sending failed → the text is kept and a line names the failed command (DLG-CMN-04)
- state agent-only: the item's state does not accept feedback → Feedback to agent is not offered and a line says why

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Thread | earlier comments on the item or the passage, each with author (person or agent), role, time and text | read-only; replies are indented; a comment's chips open items |
| Composer | text with chips and Markdown | Return adds a line; ⌘↩ sends; typing @ offers the people and agents of the project |
| Kind | Feedback to agent or Comment for people | a segmented control; Feedback to agent sends the text to the issue and moves it to feedback-provided; Comment leaves its state alone |
| Send | the primary action | disabled until text is entered; the comment is attributed to the person and the acting role |

</div>

**Entry and exit.**

- entry: Comment on an item, a selected passage or an annotation (SCR-DOC-01); Reply on a comment
- ⌘↩ sends; Esc closes and keeps the unsent text as a draft

### DLG-CMN-03 Confirm a consequential action { #dlg-cmn-03 }

**Kind:** Sheet · **Use cases:** [UC-SET-10](setup.md#uc-set-10), [UC-DEF-12](define.md#uc-def-12), [UC-IMPL-14](implement.md#uc-impl-14) · **Status:** draft

**Purpose.** For actions that are not gates but are not harmless: the person reads what will happen before it does.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Confirm a consequential action", id: "DLG-CMN-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Withdraw").font(.title3); IDChip(id: "F-14"); Text("Paper call sheets").font(.headline) }.id("E1").callout(1, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 3) {
    Text("· 2 downstream issues close as not planned (#52, #53)").font(.caption)
    Text("· merged code for #52 stays; the developer is told").font(.caption)
    Text("· the feature stays in the definition as withdrawn").font(.caption)
    Text("This cannot be undone; a new feature would have to be filed.").font(.caption).foregroundStyle("#e03131")
  }.id("E2").callout(2, alignment: .topTrailing)
  TextEditor(text: "Reason (required)").frame(height: 48).id("E3").callout(3, alignment: .topTrailing)
  HStack { Spacer(); Button("Cancel").id("E5").callout(5, alignment: .top); Button("Withdraw F-14").foregroundStyle("#e03131").id("E4").callout(4, alignment: .top) }
}
.padding(16).frame(width: 480)
```

**States.**

- state running: the command is running → controls locked with a progress line
- state failed: the command failed → a banner names it with Retry and Show log (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Action and target | the action in words and the item it applies to, as an ID chip | read-only; the action's name is the button's name |
| Consequences | what will change, what will not, and anything that cannot be reversed, one line each | read-only; the last line says whether the action can be undone |
| Reason | text | required when the action is a withdrawal or removal; optional otherwise |
| Confirm | the action named in the button, never "OK" | the primary action unless the action is destructive, where it is shown in red and Cancel is the default (Return) |
| Cancel | closes without doing anything | Esc |

</div>

**Entry and exit.**

- entry: any action that closes, withdraws or removes something (UC-DEF-12 withdraw a work item, UC-SET-10 remove a project) and any action that cannot be undone and is not a gate
- Return confirms unless the action is destructive; Esc cancels

### DLG-CMN-04 Problem and recovery { #dlg-cmn-04 }

**Kind:** Sheet · **Use cases:** [UC-SESS-01](sessions.md#uc-sess-01), [UC-SESS-05](sessions.md#uc-sess-05), [UC-DOC-01](docs.md#uc-doc-01), [UC-DOC-03](docs.md#uc-doc-03), [UC-SET-01](setup.md#uc-set-01), [UC-SET-05](setup.md#uc-set-05), [UC-SET-09](setup.md#uc-set-09), [UC-SPEC-11](specify.md#uc-spec-11) · **Status:** draft

**Purpose.** A failure the person can act on: what was tried, in what words and in what command, and the one thing to do next.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Problem and recovery", id: "DLG-CMN-04", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Icon("exclamationmark.triangle"); Text("Could not read the issues of CallSheet-macOS").font(.title3) }.id("E1").callout(1, alignment: .topTrailing)
  Text("The issue client exited with status 1: no forge token found.").font(.callout)
  VStack(alignment: .leading, spacing: 4) {
    Text("Command").font(.caption).foregroundStyle(.secondary)
    CodeBlock(code: "sio issues list --project CallSheet-macOS --label ready").id("E2").callout(2, alignment: .topTrailing)
    Button("Copy command", systemImage: "doc.on.doc")
  }
  DisclosureGroup("Show log") { TerminalPane(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3").callout(3, alignment: .topTrailing)
  HStack { Button("Fix setup…").id("E4").callout(4, alignment: .top); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16).frame(width: 520)
```

**States.**

- state retrying: running → the line "Retrying…" with a spinner
- state resolved: the retry worked → the sheet closes and the view refreshes
- state inline: a failure that affects part of a view → the same content as a banner in that part with Retry and Show log (PAT-5); the sheet is used when the failure blocks the person's action

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| What failed | the plain-language action that did not happen, for example "Could not read the issues of CallSheet-macOS" | read-only; the first line is the cause in words |
| Command | the exact command that failed, its working folder and its exit status | read-only monospaced text; Copy command |
| Output | the command's last lines of output | collapsed; Show log expands it and offers Reveal in Finder for the full log |
| Fix setup | the setup step that addresses the cause (missing client, no forge token, plugin not enabled, project not trusted) | opens the setup window on that step (SCR-SET-01); absent when the cause is not setup |
| Retry | runs the same command again | the primary action; never repeats an action that has an effect without saying so |

</div>

**Entry and exit.**

- entry: any failed client call in any app; Fix setup from the setup checklist
- Return retries; Esc closes and leaves the banner in place


