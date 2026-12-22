# Accept and deliver

**App:** SpecItOut · **Stage:** Test, Deliver · **Personas:** 

## Use cases

### UC-DEL-01 Check release readiness { #uc-del-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | release-scribe agent | — | [SCR-DEF-07](define.md#scr-def-07) | [FL-DEL-01](#fl-del-01) |

**Serves.** [F-DEL-2](../definition/features/deliver.md#f-del-2-assemble-check-and-decide-a-release) · **Satisfies.** F-DEL-2.AC1

**Goal.** See what is accepted, what blocks and whether every review is approved or waived.

**Preconditions.**

1. An implementation project has at least one accepted work item since the last release.

**Trigger.** The person opens the Release view (⌘3) of SpecItOut.

**Main success scenario.**

1. The readiness panel shows the candidate's version, the work items included and, for each, a checkmark, a warning or a blocker (SCR-DEF-07).
2. The checks run `sio release check` and list: unaccepted items, open bugs at or above a severity, unapproved or unwaived reviews, suspects and drafts left, and a failing build of the documentation.
3. The person selects a blocker; the inspector shows its cause with an ID chip that opens the item.
4. The person changes the severity threshold; the panel recomputes.

**Alternatives and exceptions.**

- **2a** the check fails to run → a banner shows the command and Retry.
- **1a** a repository of the product is not in the workspace → a warning names it; readiness cannot be called complete.

**Postconditions and record.** Nothing is written.

**Gate.** None.

**Without the app.** `sio release check --since v1.2.0 --severity high` in the implementation project.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-02 Review release notes { #uc-del-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | release-scribe agent | — | [SCR-DEF-07](define.md#scr-def-07) | [FL-DEL-01](#fl-del-01) |

**Serves.** [F-DEL-2](../definition/features/deliver.md#f-del-2-assemble-check-and-decide-a-release) · **Satisfies.** F-DEL-2.AC1

**Goal.** Read the release notes the agent drafted and adjust them.

**Preconditions.**

1. A release candidate exists.

**Trigger.** The person selects the Notes tab in the release view (SCR-DEF-07).

**Main success scenario.**

1. The notes are shown in an editor with the preview beside it; the agent's draft groups changes by work item with the criteria they satisfy.
2. The person edits wording, or asks the release-scribe agent for a rewrite with a comment; the agent redrafts.
3. The notes are saved as the candidate's notes file in the working tree (not yet a release).

**Alternatives and exceptions.**

- **1a** no notes yet → the person chooses Draft notes and the agent starts.

**Postconditions and record.** A notes file exists with the person as editor; the release is not yet recorded.

**Gate.** None.

**Without the app.** The skill sdd-deliver with the release-scribe agent; edit `releases/draft-v1.3.0.md`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-03 Decide go or no-go { #uc-del-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | PER-DEV | — | [SCR-DEF-07](define.md#scr-def-07), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-DEL-01](#fl-del-01) |

**Serves.** [F-DEL-2](../definition/features/deliver.md#f-del-2-assemble-check-and-decide-a-release) · **Satisfies.** F-DEL-2.AC2, F-DEL-2.AC3, F-DEL-2.AC4, F-DEL-2.AC5

**Goal.** Decide go or no-go; a go writes the release record and tags the version.

**Preconditions.**

1. The candidate has notes and no unresolved blocker, or the person will record an override reason.

**Trigger.** The person presses Decide release… in the release view (⌘↩).

**Main success scenario.**

1. The gate sheet opens (DLG-GATE-01) with the version, the work items, the readiness result, the notes and the tag that will be written.
2. The person chooses Go; the app records the release with the notes file, the person as decider and the tag: `sio release record 1.3.0 --notes-file … --go-by human:ana --tag`.
3. The release view shows the release as recorded with its tag; the cards of its work items move to Accepted and delivered.
4. The person chooses No-go instead, with a reason; nothing is recorded and the candidate remains with the reason as a comment on it.

**Alternatives and exceptions.**

- **1a** a blocker remains → Go is disabled; a person may choose Override and give a reason, which `--override` records.
- **2a** the tag already exists or the working tree is not clean → the command refuses, the sheet shows why, and nothing is written (PAT-5).

**Postconditions and record.** The release record exists under releases/ with the notes, the deciding person and the tag; the record is permanent.

**Gate.** The Release gate. The Product Owner decides and the developer is told; evidence: the readiness result and the notes. Release go/no-go is a person's decision in every review preset.

**Without the app.** `sio release check`, then `sio release record 1.3.0 --notes-file releases/draft-v1.3.0.md --go-by human:ana --tag`. A recorded no-go is not in the plugins (UXQ-1); no-go means not running the record.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-04 Publish documentation sites { #uc-del-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-DOC-01](docs.md#scr-doc-01) | — |

**Serves.** [F-DEL-3](../definition/features/deliver.md#f-del-3-publish-sites-and-bring-release-feedback-back)

**Goal.** Publish each repository's documentation site for the release.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-05 Bring release feedback back { #uc-del-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [DLG-DEF-01](define.md#dlg-def-01), [DLG-DEF-02](define.md#dlg-def-02) | — |

**Serves.** [F-DEL-3](../definition/features/deliver.md#f-del-3-publish-sites-and-bring-release-feedback-back)

**Goal.** Turn feedback on a release into new features or change requests linked to that release.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-06 Assemble the release candidate { #uc-del-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | release-scribe agent | — | [SCR-DEF-07](define.md#scr-def-07) | [FL-DEL-01](#fl-del-01) |

**Serves.** [F-DEL-2](../definition/features/deliver.md#f-del-2-assemble-check-and-decide-a-release)

**Goal.** Add the accepted work items and fixes since the last release to a candidate, which the readiness report then checks.

**Preconditions.**

1. At least one work item is accepted since the last release.

**Trigger.** The person chooses New release candidate in the release view.

**Main success scenario.**

1. The candidate dialog proposes the next version from the change kinds (patch for fixes, minor for features) and lists accepted work items and closed bugs since the last tag (SCR-DEF-07).
2. The person unticks any item to leave it out; the readiness result updates.
3. The candidate is saved as an open candidate; the release-scribe agent drafts notes (UC-DEL-02).

**Alternatives and exceptions.**

- **1a** nothing has been accepted → "Nothing to release" and the last release.

**Postconditions and record.** A candidate exists in the working tree; no record or tag yet.

**Gate.** None.

**Without the app.** `sio release check --since v1.2.0`; the version is chosen by hand.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-07 Distribute a tagged release { #uc-del-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-DEF-07](define.md#scr-def-07) | — |

**Serves.** [F-DEL-2](../definition/features/deliver.md#f-del-2-assemble-check-and-decide-a-release)

**Goal.** After go, see the tag and distribute the release (TestFlight and the App Store, or PyPI).

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-08 Run an acceptance item { #uc-del-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | PER-DEV (builds and runs) | — | [SCR-DEL-01](#scr-del-01), [SCR-TEST-02](test.md#scr-test-02), [DLG-CMN-02](dialogs.md#dlg-cmn-02) | — |

**Serves.** [F-DEL-1](../definition/features/deliver.md#f-del-1-accept-work-items-through-acceptance-items-run-by-the-product-owner) · **Satisfies.** F-DEL-1.AC1, F-DEL-1.AC2, F-DEL-1.AC4

**Goal.** Try the feature against its acceptance criteria and record the result of each acceptance item.

**Preconditions.**

1. The work item's implementation changes are verified and its acceptance items exist (the planner filed them from the criteria).
2. The person acts as Product Owner.

**Trigger.** The person opens the Inbox row "Try F-12: 5 acceptance items" or Accept in the card's context menu.

**Main success scenario.**

1. The acceptance list shows the work item's items with their criterion, steps, expected result and state: open, passed, failed or waived (SCR-DEL-01).
2. The person selects an item; the right pane shows its steps and expected result and the criterion it comes from.
3. Where the build must be tried, the person chooses Open build and run; BuildItOut opens on the item's run view (SCR-TEST-02), with the steps beside the running build (APP-7, UXQ-3).
4. The person follows the steps, then chooses Pass, Fail or Waive. Pass records the result; Fail asks what was observed and files a bug linked to the item; Waive asks for a reason.
5. The list updates the item's state and the work item's count, for example "3 of 5 passed".

**Alternatives and exceptions.**

- **3a** BuildItOut is not installed → the steps are shown with the terminal commands that build and run the product; the person records the result here.
- **4a** the person chooses Fail → the sheet asks for the observed result and offers to attach a note or screenshot; the bug is filed at triage citing the criterion and the work item (UC-COR bug path).
- **4b** the person chooses Waive → a reason is required and the item shows it wherever the work item is shown.

**Postconditions and record.** Each result is recorded with `human:<alias>`, the acting role and what was observed; a failed item has a linked bug.

**Gate.** None; acceptance is decided in UC-DEL-09.

**Without the app.** `sio items status --work-item F-12`, `sio items result ITEM --outcome pass --observed "…"`, `sio items result ITEM --outcome fail --observed "…" --bug`, `sio items result ITEM --outcome skip --observed "reason"` for a waiver.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEL-09 Accept a work item { #uc-del-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEL-01](#scr-del-01), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-DEL-1](../definition/features/deliver.md#f-del-1-accept-work-items-through-acceptance-items-run-by-the-product-owner) · **Satisfies.** F-DEL-1.AC3

**Goal.** Accept a work item once every acceptance item has passed or been waived and its verification items are resolved.

**Preconditions.**

1. Every acceptance item of the work item is passed or waived; no linked bug is open.

**Trigger.** The person presses Accept work item… in the acceptance list (⌘↩) or on the Inbox row "Accept F-12".

**Main success scenario.**

1. The gate sheet opens (DLG-GATE-01) listing the acceptance items with results and waiver reasons, the verification items and their results, and the linked bugs and their state.
2. The sheet states the consequence: the work item becomes accepted and is offered to the next release candidate.
3. The person chooses Accept; the app runs `sio items accept` for the work item with `--actor human:<alias>` and the acting role.
4. The card moves to Accepted and delivered by derivation (SCR-DEF-01).

**Alternatives and exceptions.**

- **1a** an item is open or failed → Accept is disabled and the sheet lists them.
- **3a** the person chooses Request changes → the work item stays unaccepted and the person is returned to the list with a comment.

**Postconditions and record.** The acceptance is recorded with the person, the role and the result summary.

**Gate.** The Accept gate. The Product Owner only; evidence: every acceptance item passed or waived with a reason, verification items resolved.

**Without the app.** `sio items accept --work-item F-12 --actor human:ana`.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-DEL-01 Release { #fl-del-01 }

Use case [UC-DEL-06](#uc-del-06), [UC-DEL-01](#uc-del-01), [UC-DEL-02](#uc-del-02), [UC-DEL-03](#uc-del-03) · screens [SCR-DEF-07](define.md#scr-def-07), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Accepted work items exist"])
  N2["Assemble the release candidate"]
  N3["release-scribe checks readiness and drafts notes"]:::agent
  N4{"Any blocker?"}
  N5["Resolve or override the blocker"]
  N6["Read and adjust the notes"]
  N7[["Release gate: go or no-go"]]:::gate
  N8{"Decision?"}
  N9["Record the release and tag the version"]
  N10(["Release recorded and tagged"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 -- "yes" --> N5
  N4 -- "no" --> N6
  N5 --> N3
  N6 --> N7
  N7 --> N8
  N8 -- "go" --> N9
  N8 -- "no-go" --> N2
  N9 --> N10
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The release path of a product. A no-go records nothing and returns to the candidate.

## Screens and dialogs

### SCR-DEL-01 Acceptance items { #scr-del-01 }

**Kind:** View · **Use cases:** [UC-DEL-08](#uc-del-08), [UC-DEL-09](#uc-del-09) · **Status:** draft

**Purpose.** The product owner's list of what to try for one work item, and the place the Accept decision is taken.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Acceptance items — SpecItOut", id: "SCR-DEL-01", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Accept F-10 · Share a sheet by link").font(.title2)
      Pill(text: "3 of 5 passed", tint: "#f08c00")
      Spacer()
      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .top).ref("F-DEL-1.AC3")
    }
    List {
      Row("TC-A1  Create a link for a sheet", subtitle: "F-10.AC1", detail: "passed")
      Row("TC-A2  Open the link without an account", subtitle: "F-10.AC2", detail: "passed")
      Row("TC-A3  Revoke a link", subtitle: "F-10.AC3", detail: "failed · bug #58").selected()
      Row("TC-A4  Link expires after seven days", subtitle: "F-10.AC4", detail: "open")
      Row("TC-A5  A link shows the latest sheet", subtitle: "F-10.AC5", detail: "waived: ben")
    }.id("E2").callout(2, alignment: .topTrailing).ref("F-DEL-1.AC1")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("TC-A3 Revoke a link").font(.headline)
    HStack { IDChip(id: "F-10.AC3"); IDChip(id: "bug #58") }
    Text("1. Create a link. 2. Revoke it. 3. Open the old link.").font(.caption)
    Text("Expected: the page says the link is no longer valid.").font(.caption)
    Text("Observed: the sheet still opens.").font(.caption).foregroundStyle("#e03131")
    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3").callout(3, alignment: .topTrailing)
    Button("Open build and run").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
  }
  .padding(10).frame(width: 290)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["⏺ sio items status --work-item F-10", "  3 of 5 passed · 1 failed · 1 open"])
}
```

**States.**

- state none: the work item has no acceptance items → "No acceptance items" and the criteria they would come from
- state complete: every item passed or waived → Accept work item… is enabled
- state stale: a refresh failed → banner with the failed command and Retry (PAT-5)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Accept work item… | the Accept gate | primary; disabled with the open or failed items listed on hover; opens the gate sheet (DLG-GATE-01) |
| Acceptance list | the work item's acceptance items from `sio items status` | each row has the item, its criterion and its state: open, passed, failed (with the bug), waived (with who and why) |
| Result controls | Pass, Fail and Waive… for the selected item | Fail asks what was observed and files a bug linked to the item; Waive requires a reason |
| Open build and run | a hand-off to the build and run view of BuildItOut for this item (SCR-TEST-02) | opens that app on the item (APP-7); when it is not installed, shows the steps and the terminal commands (UXQ-3) |

</div>

**Entry and exit.**

- entry: the card's Accept action in the Release view or the Inbox row "Try F-10"
- ⌘↩ opens the gate sheet when enabled; 1, 2 and 3 record Pass, Fail and Waive on the selected row

## UX requirements

### UXR-DEL-001 A release record is permanent { #uxr-del-001 }

A release is something other people relied on. Its record is history, and history is not edited.

| | Statement |
|---|---|
| C1 | A recorded release MUST be shown read-only with no control that edits or deletes it. |
| C2 | A mistake in a recorded release MUST be corrected in the next release's notes, and the interface MUST say so where the record is shown. |
| C3 | A go MUST write the record and the tag together; if either cannot be written, neither MUST be. |
| C4 | A no-go MUST leave the release history unchanged. |
| V1 | Open a recorded release: no edit or delete control exists, and the notice about the next release is shown. |
| V2 | Force the tag to fail (an existing tag): no record is written and the sheet shows why. |
| V3 | Choose No-go: the release history has the same entries as before. |
