# Code review

**App:** BuildItOut · **Stage:** Implement · **Personas:** 

## Use cases

### UC-REV-01 Review a work item's change map { #uc-rev-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | review-packer agent, challenger agent | — | [SCR-REV-01](#scr-rev-01), [SCR-REV-02](#scr-rev-02), [SCR-REV-03](#scr-rev-03) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement) · **Satisfies.** F-REV-1.AC1, F-REV-1.AC2

**Goal.** Read the changes of a work item once, grouped by requirement, file and symbol, with changes that trace to no requirement shown apart.

**Preconditions.**

1. Every implementation issue of the work item is at in-review, and the review-packer agent has written the review pack.

**Trigger.** The person opens Review (⌘3) and selects the work item, or opens the 'Review work item F-12' row of the inbox (SCR-SHELL-06).

**Main success scenario.**

1. Review lists work items that have issues at in-review, each with its issue count, requirements and age (SCR-REV-01).
2. The person selects a work item; the change map shows one group per requirement with its title, its acceptance criteria, the issues that implemented it, and the tests that cover it (SCR-REV-01).
3. Under each requirement the changes are listed by file and by symbol with counts of added and removed lines.
4. Changes that trace to no requirement are listed apart under 'Changes with no requirement', each with the reason the agent gave (build file, refactor, unknown).
5. The header shows the checks that ran: tests, documents check and the challenger's findings.
6. For any node the person clicks Open diff (UC-REV-12), asks about it (UC-REV-03), or marks it read; the progress count of read nodes updates.
7. When every node is read and no correction is open, Approve review… is enabled (UC-REV-06).

**Alternatives and exceptions.**

- **2a** no pack exists → 'No review pack' with Run review-packer, which opens the start sheet (DLG-SESS-01).
- **2b** the work item's branch moved since the pack was written → a banner says so with Refresh pack; the read marks are kept for nodes whose diff did not change (PAT-9).
- **4a** the person disagrees that a change is untraced → Request correction… files a specification or code correction (DLG-REV-01).
- **1a** a work item has issues at in-review and others still in-progress → it is listed as 'not ready' and Approve review… stays disabled.

**Postconditions and record.** Read marks are kept locally; nothing is written to the project until the person decides (UC-REV-06, UC-REV-04).

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** The sdd-review skill in an agent session: the review-packer agent writes the pack; `sio issues list --label in-review`; `git diff` per file. The plugins have no `sio review map` command (UXQ-1); the map is read from the pack the review-packer agent writes.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-02 Read the knowledge pack { #uc-rev-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-REV-02](#scr-rev-02) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement)

**Goal.** Read the notes the reviewer needs, in order, with draft primers for gaps.

**Preconditions.** _To write._

**Trigger.** The person opens the knowledge pack from the change map (SCR-REV-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-03 Ask about a change { #uc-rev-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | agent | — | [SCR-REV-01](#scr-rev-01), [DLG-CMN-02](dialogs.md#dlg-cmn-02) | — |

**Serves.** [F-REV-2](../definition/features/review.md#f-rev-2-ask-about-a-change-and-request-corrections) · **Satisfies.** F-REV-2.AC1

**Goal.** Comment on a line or symbol; the agent answers in the review.

**Preconditions.** _To write._

**Trigger.** The person clicks Ask on a change-map node or a diff line (SCR-REV-01, DLG-CMN-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-04 Request a correction { #uc-rev-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [DLG-REV-01](#dlg-rev-01) | — |

**Serves.** [F-REV-2](../definition/features/review.md#f-rev-2-ask-about-a-change-and-request-corrections) · **Satisfies.** F-REV-2.AC2

**Goal.** File a review-fix that inherits the work item, the requirement and the review item.

**Preconditions.** _To write._

**Trigger.** The person clicks Request correction… on a change (DLG-REV-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-05 Review a delta after a fix { #uc-rev-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-REV-01](#scr-rev-01) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement) · **Satisfies.** F-REV-1.AC3

**Goal.** Review only what changed since the last review.

**Preconditions.** _To write._

**Trigger.** A correction finished after a review and the work item shows 'Changed since reviewed' (SCR-REV-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-06 Approve the work-item review { #uc-rev-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | PER-ARC, challenger agent | — | [SCR-REV-01](#scr-rev-01), [DLG-GATE-01](dialogs.md#dlg-gate-01), [DLG-REV-01](#dlg-rev-01) | [FL-IMPL-01](implement.md#fl-impl-01) |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement) · **Satisfies.** F-REV-1.AC4, F-REV-1.AC5

**Goal.** Approve the review of a work item so that it merges to main, bound to the exact tree that was reviewed.

**Preconditions.**

1. The person holds the reviewer role (Developer or Architect) and every node of the change map is read.
2. No correction requested from this review is open.

**Trigger.** The person clicks Approve review… in the change map (SCR-REV-01) or presses ⌘↩ with the work item selected.

**Main success scenario.**

1. The gate sheet opens (DLG-GATE-01) with the evidence: the reviewed tree hash, nodes read, untraced changes, open findings, the challenger's result and the checks.
2. The sheet states the consequence: 'Approves 4 issues of F-12; the work item can merge to main when its tree equals the reviewed hash'.
3. The person clicks Approve.
4. The app compares the work item's current tree with the reviewed hash; they are equal.
5. The app sets approved on each in-review issue of the work item under the person's actor and adds a comment with the reviewed tree hash.
6. The sheet closes; the work item shows 'Approved, merge next' and a button that starts sdd-verify through the start sheet (DLG-SESS-01).
7. sdd-verify merges the work item when the merged tree matches the reviewed hash, and sets verified; the issues move to Verify (SCR-TEST-01).

**Alternatives and exceptions.**

- **4a** the tree differs from the reviewed hash → Approve is disabled and the sheet says 'Changed since you read it: 3 files'; the person reviews the delta (UC-REV-05).
- **3a** the person clicks Request changes instead → the correction sheet opens (DLG-REV-01); no label changes.
- **5a** one issue is no longer at in-review → the sheet lists it; the others are approved only after the person confirms the list.
- **7a** the merge conflicts or the merged tree differs → sdd-verify stops and reports; the issues stay approved and the work item shows the conflict.

**Postconditions and record.** Each issue is approved by `human:<alias>` with the role, and carries the reviewed tree hash in a comment; the decision leaves every inbox.

**Gate.** Reviewer gate of the Implement stage. An agent's command cannot set approved. The preset fast-track batches this approval per work item, which is the default here (UXR-REV-001).

**Without the app.** `sio issues label <id> --set approved --actor human:<alias>` for each issue, with a comment naming the reviewed tree; then sdd-verify merges and sets verified.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-07 Review a UI component through previews { #uc-rev-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-REV-01](#scr-rev-01) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement)

**Goal.** Judge a library component from before and after preview renders without running a consumer app.

**Preconditions.** _To write._

**Trigger.** The work item changes a component of a library project (SCR-REV-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-08 Waive a review { #uc-rev-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-REV-01](#scr-rev-01), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement) · **Satisfies.** F-REV-1.AC6

**Goal.** Waive a ready review with a reason, recorded in the release, so that the work item can be released.

**Preconditions.** _To write._

**Trigger.** The architect clicks Waive review… on a work item (SCR-REV-01, DLG-GATE-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-09 Raise a specification problem from review { #uc-rev-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | PER-ARC | — | [SCR-REV-01](#scr-rev-01), [DLG-REV-01](#dlg-rev-01) | — |

**Serves.** [F-REV-2](../definition/features/review.md#f-rev-2-ask-about-a-change-and-request-corrections) · **Satisfies.** F-REV-2.AC3

**Goal.** File a specification correction instead of a review-fix when the code follows a flawed requirement.

**Preconditions.** _To write._

**Trigger.** The person chooses 'Specification problem' in the correction sheet (DLG-REV-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-10 Review one area of a large work item { #uc-rev-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | review-packer agent | — | [SCR-REV-01](#scr-rev-01) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement)

**Goal.** Approve review sub-items separately by area, one area per sitting.

**Preconditions.** _To write._

**Trigger.** A work item's change map exceeds one sitting (SCR-REV-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-11 Close knowledge-pack gaps { #uc-rev-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | vault-scribe agent | — | [SCR-REV-02](#scr-rev-02) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement)

**Goal.** Judge each draft primer written for a gap (use, correct, not needed); the review is not ready until gaps are closed.

**Preconditions.** _To write._

**Trigger.** The pack lists gaps with draft primers (SCR-REV-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-REV-12 Open the diff behind a change { #uc-rev-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | PER-ARC | — | [SCR-REV-03](#scr-rev-03), [SCR-REV-01](#scr-rev-01) | — |

**Serves.** [F-REV-1](../definition/features/review.md#f-rev-1-review-a-work-item-once-by-requirement) · **Satisfies.** F-REV-1.AC2

**Goal.** From any change-map node, file, requirement or issue, open its diff in one step: against the base, against the reviewed hash or since the last review.

**Preconditions.**

1. A review or an issue detail is open.

**Trigger.** The person clicks Open diff on a node (SCR-REV-01), or on an issue's commit or file chip (SCR-IMPL-02, SCR-TRC-01).

**Main success scenario.**

1. The app resolves the range: the merge base with main, the work item's head, and, if a review exists, the reviewed hash.
2. The diff viewer opens beside the map on the chosen file, scrolled to the node's symbol (SCR-REV-03).
3. A range selector offers Since base, Since last review and Since reviewed hash; the viewer shows the chosen range and changed lines only by default.
4. The person clicks Open in diff tool; the app starts the diff tool the person configured on the same range.
5. Closing the viewer returns to the map at the same node (SCR-REV-01).

**Alternatives and exceptions.**

- **3a** there is no earlier review → Since last review is disabled with the reason.
- **1a** the reviewed hash is not reachable (the branch was rewritten) → a banner says so and the viewer shows the range against the merge base (PAT-9).
- **4a** no diff tool is configured → the button explains where to set one (SCR-SET-01).
- **2a** the file is binary or larger than the viewer's limit → the viewer shows the size and only the external tool is offered.

**Postconditions and record.** Reading a diff writes nothing.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `git diff <base>...<head> -- <path>`; `git diff <reviewed-hash> <head>`; `git difftool` with the same arguments.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows



## Screens and dialogs

### DLG-REV-01 Request correction { #dlg-rev-01 }

**Kind:** Sheet · **Use cases:** [UC-REV-04](#uc-rev-04), [UC-REV-06](#uc-rev-06), [UC-REV-09](#uc-rev-09) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Correction form | the change, its requirement and the review item | choice between a code correction and a specification problem |

</div>

**Entry and exit.**

- entry: Request correction… on a change or an untraced change (SCR-REV-01)

### SCR-REV-01 Review: change map { #scr-rev-01 }

**Kind:** View · **Use cases:** [UC-REV-01](#uc-rev-01), [UC-REV-03](#uc-rev-03), [UC-REV-05](#uc-rev-05), [UC-REV-06](#uc-rev-06), [UC-REV-07](#uc-rev-07), [UC-REV-08](#uc-rev-08), [UC-REV-09](#uc-rev-09), [UC-REV-10](#uc-rev-10), [UC-REV-12](#uc-rev-12) · **Status:** draft

**Purpose.** Review once per work item, by requirement, with the code one click away and approval tied to what was read.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Review: change map — BuildItOut", id: "SCR-REV-01", device: .desktop, chrome: "macos")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Review", role: "Developer", selection: "CallSheet-macOS") content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("To review").font(.headline)
      List {
        Row("F-12 Call times per department", subtitle: "4 issues in-review · 3 requirements · 1 day").selected()
        Row("F-09 Crew roster import", subtitle: "2 of 5 issues in-review", detail: "not ready")
      }
    }.padding(10).frame(width: 260).id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 8) {
      HStack {
        IDChip(id: "F-12"); Text("Change map").font(.title3)
        Spacer()
        Text("5 of 8 nodes read · tree 7c1e90a").font(.caption).foregroundStyle(.secondary)
        Button("Approve review…").buttonStyle(.borderedProminent)
      }.id("E5").callout(5, alignment: .topTrailing)
      HStack(spacing: 10) {
        Label("Tests 42 pass", systemImage: "checkmark.circle")
        Label("Documents check OK", systemImage: "checkmark.circle")
        Label("Challenger: 1 finding", systemImage: "exclamationmark.triangle")
      }.font(.caption).id("E4").callout(4, alignment: .topTrailing)
      List {
        Section("R-CAL-004 Call time per department · #40, #41") {
          Row("CallTimeGrid.swift", subtitle: "CallTimeGridView, rowFor(department:) · +96 −4", detail: "Open diff · read")
          Row("CallTime.swift", subtitle: "CallTime, validate() · +41 −0", detail: "Open diff · read")
        }
        Section("R-CAL-006 Call-time grid layout · #41") {
          Row("CallTimeGrid.swift", subtitle: "columnWidths · +22 −6", detail: "Open diff · not read")
        }
        Section("Changes with no requirement") {
          Row("Package.swift", subtitle: "adds target CallSheetCore · build file", detail: "Request correction…")
        }.id("E3").callout(3, alignment: .topTrailing)
      }.id("E2").callout(2, alignment: .topTrailing)
    }.padding(10).frame(maxWidth: .infinity)
  }
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

**States.**

- state no pack: the review-packer has not run → 'No review pack' with Run review-packer (DLG-SESS-01)
- state changed: the tree differs from the reviewed hash → banner 'Changed since you read it: 3 files' with Review delta; Approve review… is disabled (UXR-REV-001)
- state approved: the review is approved and unmerged → 'Approved at tree 7c1e90a; merge next' with Start sdd-verify

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Work items to review | work items with issues at in-review | each row shows the work item chip, its issue count, requirements and age; a work item with unfinished issues is marked 'not ready' |
| Change map | the review pack of the selected work item | one group per requirement with its title and acceptance criteria, then files, then symbols with added and removed line counts; each node has Open diff, Ask and a read mark |
| Untraced changes | changes in the pack that trace to no requirement | listed apart with the reason the agent gave; each has Request correction… |
| Checks | tests, the documents check and the challenger's findings of the work item | each shows pass, fail or missing with a link to its output |
| Review progress and Approve review… | count of nodes read and the reviewed tree hash | the button is disabled until every node is read and no correction is open; the hover names what is missing; it opens DLG-GATE-01 |

</div>

**Entry and exit.**

- entry: Review in the view picker (⌘3), or the inbox row 'Review work item' (APP-7)
- Open diff on a node opens the diff viewer beside the map (SCR-REV-03); the knowledge pack opens as a pane (SCR-REV-02)
- Ask opens the comment popover (DLG-CMN-02); Request correction… opens DLG-REV-01
- ⌘↩ opens the approval sheet when enabled (DLG-GATE-01); Esc closes it

### SCR-REV-02 Knowledge pack { #scr-rev-02 }

**Kind:** Pane · **Use cases:** [UC-REV-01](#uc-rev-01), [UC-REV-02](#uc-rev-02), [UC-REV-11](#uc-rev-11) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Pack notes | the vault notes the review-packer selected, in reading order | read-only, with draft primers marked for gaps |

</div>

**Entry and exit.**

- entry: Knowledge pack in the change map (SCR-REV-01)

### SCR-REV-03 Diff viewer { #scr-rev-03 }

**Kind:** Pane · **Use cases:** [UC-REV-01](#uc-rev-01), [UC-REV-12](#uc-rev-12) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Diff | git diff of the selected range | range selector: Since base, Since last review, Since reviewed hash; Open in diff tool |

</div>

**Entry and exit.**

- entry: Open diff on any change-map node, file, requirement or issue (UC-REV-12)

## UX requirements

### UXR-REV-001 Approval is bound to the reviewed tree { #uxr-rev-001 }

Without this, a change made after the reading would be approved with it.

| | Statement |
|---|---|
| C1 | The app MUST record the tree hash of the work item as it was when the person read the change map, and show it in the approval evidence. |
| C2 | The app MUST compare the current tree with the recorded hash when the gate opens, when the person approves and when the merge starts. |
| C3 | When the hashes differ the app MUST warn, name the changed files, disable Approve and offer the delta review. |
| C4 | The recorded hash MUST be written with the approval so that a later reader can check what was approved. |
| V1 | Read a work item, push a new commit to its branch, open the gate; the sheet warns and Approve is disabled. |
| V2 | Approve; the approval comment on each issue names the tree hash. |
