# Trace

**App:** Shared kit · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-TRC-01 Trace a feature forward { #uc-trc-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-TRC-01](#scr-trc-01) | — |

**Serves.** [F-TRC-1](../definition/features/trace.md#f-trc-1-trace-forward-and-backward) · **Satisfies.** F-TRC-1.AC1, F-TRC-1.AC3

**Goal.** Follow a feature or requirement to everything built from it, and see what is missing on the way.

**Preconditions.**

1. A feature, requirement or design item exists in a project of the workspace.

**Trigger.** The person clicks an ID chip and chooses Trace (⌥⌘T), or opens Trace in the sidebar and enters an ID (SCR-TRC-01).

**Main success scenario.**

1. The trace shows the chosen item in the middle, upstream items to its left and downstream items to its right, in columns: feature, design, requirement, issue, commit, test, documentation, bug, release (SCR-TRC-01).
2. Each link shows its type, the version it cites and its status (open, closed, verified, released).
3. The person expands a column to see all its items; a broken or missing link is drawn dashed with "not found".
4. The person clicks any item; the inspector shows it and Open in <app> goes to its owning app (APP-7).
5. The person turns on Cost to show implementation cost per requirement (UC-CST-02).

**Alternatives and exceptions.**

- **1a** the ID does not exist → "No item F-99 in this workspace" with the nearest IDs.
- **3a** a link goes into a project that is not in the workspace → the item is shown with its qualified ID and "project not in workspace"; Add project… (UC-TRC-05).
- **1b** a large chain → each column pages at 50 items with a count.

**Postconditions and record.** Nothing is written.

**Gate.** None.

**Without the app.** `sio-docs show F-12`, `sio-docs lens F-12` for what cites it; `sio issues list --spec-ref F-12`; `git log --grep "Spec-Ref: F-12"`; there is no `sio trace` command yet (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TRC-02 Trace code back to its reason { #uc-trc-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-TRC-01](#scr-trc-01) | — |

**Serves.** [F-TRC-1](../definition/features/trace.md#f-trc-1-trace-forward-and-backward) · **Satisfies.** F-TRC-1.AC2, F-TRC-1.AC3

**Goal.** From a file, symbol or commit, find the requirement, design and feature that explain it.

**Preconditions.**

1. An implementation project with commits that cite requirements.

**Trigger.** The person drops a file onto Trace, pastes a path or symbol into the trace's search field, or chooses Trace to requirement on a file in an issue's changes (SCR-TRC-01).

**Main success scenario.**

1. The app finds the commits that touch the file (`git log --follow`) and reads their trailers (`Spec-Ref`, `Issue`).
2. The trace shows the file in the middle with the commits, their issues and the requirements they cite to its left, and those requirements' designs and feature further left.
3. The person opens any item; the inspector shows it with its wording at the version the commit cited and the current wording.

**Alternatives and exceptions.**

- **1a** the file has commits without trailers → they are listed as "no requirement cited" and counted as a gap (UC-TRC-03).
- **2a** the cited requirement changed since → the link shows "cited 1.1.0, now 1.3.0" and is a suspect (UC-TRC-04).

**Postconditions and record.** Nothing is written.

**Gate.** None.

**Without the app.** `git log --follow -- <file>`; read the `Spec-Ref:` trailers; `sio-docs show R-CAL-004`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TRC-03 Find coverage gaps { #uc-trc-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-TRC-02](#scr-trc-02) | — |

**Serves.** [F-TRC-2](../definition/features/trace.md#f-trc-2-gaps-and-suspects) · **Satisfies.** F-TRC-2.AC1

**Goal.** Find what is not covered: requirements with no test, features with no design, issues with no governing requirement.

**Preconditions.**

1. A project with a definition or specification tier.

**Trigger.** The person opens Trace, Gaps (SCR-TRC-02), or clicks a gap count in a report.

**Main success scenario.**

1. The Gaps list shows, per kind, the items that lack coverage with their owner and age (SCR-TRC-02).
2. The person filters by kind, area or owner and selects an item; the inspector shows what it lacks and what would cover it.
3. The person chooses Open in <app> to add a design, a test case or a requirement, or Accept gap with a reason.

**Alternatives and exceptions.**

- **1a** no gaps → "Every requirement has a test case" with the date checked.
- **3a** Accept gap → the reason is posted as a comment on the item's issue; the gap is listed as "accepted" and no longer counted.

**Postconditions and record.** Accepting a gap records the person, the reason and the date on the issue.

**Gate.** Accepting a gap is a person's decision.

**Without the app.** `sio-docs coverage --tier specification` and `sio-docs coverage --tier design` warn about uncovered items.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TRC-04 Confirm or clear suspects { #uc-trc-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-UX | — | — | [SCR-TRC-02](#scr-trc-02), [DLG-TRC-01](#dlg-trc-01) | — |

**Serves.** [F-TRC-2](../definition/features/trace.md#f-trc-2-gaps-and-suspects) · **Satisfies.** F-TRC-2.AC2, F-TRC-2.AC3, F-TRC-2.AC4

**Goal.** For each item an upstream change made suspect, decide it still holds or must change, and leave the reason.

**Preconditions.**

1. One or more items I own are suspect.

**Trigger.** The inbox shows "Suspect: UC-DEF-05" or the person opens Trace, Suspects (SCR-TRC-02).

**Main success scenario.**

1. The Suspects list shows each suspect item with the upstream item that changed, the version pinned and the version now, grouped by owner (SCR-TRC-02).
2. The person selects a suspect; the inspector shows the upstream change as a comparison and the suspect's cited clauses.
3. The person clicks Confirm… ; the sheet asks for the reason in a sentence and shows "This repins UC-DEF-05 to definition 0.4.0" (DLG-TRC-01).
4. The person clicks Confirm; the item leaves the list.
5. Or the person clicks Revise… ; the item opens in its owning app to be drafted and changed (APP-7).

**Alternatives and exceptions.**

- **3a** the person is not the owner → Confirm is offered with "Acting as Product Owner"; recorded with the role.
- **4a** the plugin command fails → the sheet stays open with the error (DLG-CMN-04).
- **1a** an agent proposed that the suspect still holds → its proposal is shown as a hint in the inspector; Confirm is still the person's.

**Postconditions and record.** Confirm runs the repin and records the reason on the item's issue with `--actor human:<alias>`, the acting role and the date.

**Gate.** Only a person confirms; no agent command repins (F-TRC-2.AC4).

**Without the app.** `sio-docs suspects --json`; `sio-docs repin UC-DEF-05` and, after the reason is posted as a comment `sio issues comment <n> --body "…"`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TRC-05 Inspect a chain across projects { #uc-trc-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-TRC-01](#scr-trc-01) | — |

**Serves.** [F-TRC-1](../definition/features/trace.md#f-trc-1-trace-forward-and-backward)

**Goal.** Follow a chain across domain projects through qualified IDs, at their pinned versions.

**Preconditions.** _To write._

**Trigger.** A trace link cites a qualified ID such as `Calendar:F-3`.

**Main success scenario.**

1. The trace opens the other project's item at the pinned version when the project is in the workspace (SCR-TRC-01).

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TRC-06 Browse a repository's change log { #uc-trc-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-TRC-03](#scr-trc-03) | — |

**Serves.** [F-TRC-3](../definition/features/trace.md#f-trc-3-change-log)

**Goal.** List every change applied to a repository (ID, version, kind, IDs touched, approver) and open one as a comparison.

**Preconditions.** _To write._

**Trigger.** The person opens Trace, Change log (SCR-TRC-03).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-TRC-07 Read the domain report { #uc-trc-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | release-scribe agent | — | [SCR-TRC-04](#scr-trc-04) | — |

**Serves.** [F-TRC-3](../definition/features/trace.md#f-trc-3-change-log)

**Goal.** For a feature of a domain product, see per component its specification version, build, review, verification and release.

**Preconditions.** _To write._

**Trigger.** The person opens Trace, Domain report (SCR-TRC-04).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows



## Screens and dialogs

### DLG-TRC-01 Confirm suspect { #dlg-trc-01 }

**Kind:** Sheet · **Use cases:** [UC-TRC-04](#uc-trc-04), [UC-DES-07](design.md#uc-des-07) · **Status:** draft

**Purpose.** One sentence of reason is the price of saying nothing needs to change.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Confirm suspect", id: "DLG-TRC-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Confirm that UC-DEF-05 still holds").font(.title3).bold()
  HStack { IDChip(id: "UC-DEF-05"); Text("cites"); IDChip(id: "F-12.AC2"); Text("changed in definition 0.4.0").font(.caption).foregroundStyle(.secondary) }.id("E1").callout(1, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 2) { Text("Why nothing needs to change"); TextEditor(text: "The use case does not state the notification time; the AC change is within its wording.").frame(height: 70) }.id("E2").callout(2, alignment: .topTrailing)
  Text("This repins UC-DEF-05 to definition 0.4.0 and posts the reason on issue #44, as Product Owner (ana).").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
}
.padding(16).frame(width: 520)
```

**States.**

- state failed: the plugin command failed → the sheet stays with the error (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Suspect | the item, the upstream item that changed and the clause | read-only chips with versions |
| Reason | the person's sentence | required; becomes the comment on the item's issue |
| Effect | the repin that will run and where the reason is posted | read-only text naming the acting role and alias |
| Confirm | reason and effect | runs the repin and posts the reason; disabled until the reason is not empty |

</div>

**Entry and exit.**

- entry: Confirm… on a suspect (SCR-TRC-02), or in the owning app's item view
- ⌘↩ confirms; Esc cancels

### SCR-TRC-01 Forward and backward trace { #scr-trc-01 }

**Kind:** View · **Use cases:** [UC-NAV-03](navigation.md#uc-nav-03), [UC-TRC-01](#uc-trc-01), [UC-TRC-02](#uc-trc-02), [UC-TRC-05](#uc-trc-05), [UC-SPEC-06](specify.md#uc-spec-06), [UC-CST-02](reports.md#uc-cst-02) · **Status:** draft

**Purpose.** The trace of one item in both directions, composed from citations, issue links, commit trailers and ledgers.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Forward and backward trace — SpecItOut", id: "SCR-TRC-01", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Trace", role: "Architect", selection: "Trace") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Trace").font(.title2); TextField("ID, file or symbol", text: "R-CAL-004").frame(width: 220); Toggle("Cost", isOn: false); Spacer(); Picker("Direction", selection: "Both") { Text("Back"); Text("Both"); Text("Forward") }.pickerStyle(.segmented) }.id("E1").callout(1, alignment: .topTrailing)
    HStack(alignment: .top, spacing: 14) {
      VStack(alignment: .leading, spacing: 4) { Text("Feature").font(.caption).foregroundStyle(.secondary); IDChip(id: "F-12"); Text("Call times").font(.caption); Text("Design").font(.caption).foregroundStyle(.secondary); IDChip(id: "UC-DEF-05"); IDChip(id: "SCR-DEF-03") }.id("E2").callout(2, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) { Text("Requirement").font(.caption).foregroundStyle(.secondary); IDChip(id: "R-CAL-004").background("#e7f5ff"); Text("v1.2.0").font(.caption) }.id("E3").callout(3, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) { Text("Issue").font(.caption).foregroundStyle(.secondary); IDChip(id: "#41"); Pill(text: "verified", tint: "#2f9e44"); IDChip(id: "#57"); Pill(text: "in-review", tint: "#1c7ed6") }.id("E4").callout(4, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) { Text("Commit · test · docs").font(.caption).foregroundStyle(.secondary); Text("a1b2c3d Spec-Ref R-CAL-004").font(.caption).monospaced(); IDChip(id: "TC-12"); Text("TC-13 — not found").font(.caption).foregroundStyle("#e03131") }.id("E5").callout(5, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) { Text("Release").font(.caption).foregroundStyle(.secondary); Pill(text: "1.3.0 planned", tint: "#868e96") }
    }
    .padding(8).border(.separator)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("R-CAL-004").font(.headline); Text("Notify members within one minute of a call-time change.").font(.callout); Text("Cited at 1.1.0, now 1.2.0").font(.caption).foregroundStyle("#f08c00"); Button("Open in SpecItOut").buttonStyle(.borderedProminent) }
  .padding(10).frame(width: 300).id("E6").callout(6, alignment: .topTrailing)
} terminal: {
  AgentDock()
}
```

**States.**

- state not found: the ID does not exist → "No item F-99 in this workspace" with the nearest IDs
- state outside: a link into a project not in the workspace → the item shown with its qualified ID and Add project…
- state loading: the chain is being composed from the issue and doc clients → progress per source; partial results show

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Query | an ID, a file or a symbol | typing finds the item; a dropped file traces back; Direction picks back, both or forward; Cost shows implementation cost per requirement |
| Upstream | features and designs that this item cites | chips with title and version cited |
| Item | the chosen item | highlighted; its version and status |
| Downstream issues | issues that cite this item through `--spec-ref` or links | chip, state pill and version |
| Evidence | commits, test cases and documentation | commit hash with its trailers; a missing item drawn dashed with "not found" |
| Inspector | the selected item | its wording at the cited and the current version; Open in <app> goes to its owning app (APP-7) |

</div>

**Entry and exit.**

- entry: Trace in the sidebar; Trace in an ID chip's menu (⌥⌘T); Trace to requirement on a file
- Arrow keys move between items; Return opens the selected one in its owning app

### SCR-TRC-02 Gaps and suspects { #scr-trc-02 }

**Kind:** View · **Use cases:** [UC-TRC-03](#uc-trc-03), [UC-TRC-04](#uc-trc-04) · **Status:** draft

**Purpose.** Suspects and gaps in one place, with owners. Confirming is a person's decision.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gaps and suspects — SpecItOut", id: "SCR-TRC-02", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Trace", role: "Product Owner", selection: "Trace") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Gaps and suspects").font(.title2); Spacer(); Picker("Show", selection: "Suspects") { Text("Suspects (2)"); Text("Gaps (5)") }.pickerStyle(.segmented) }.id("E1").callout(1, alignment: .topTrailing)
    List {
      Row("UC-DEF-05 · Add a call time", subtitle: "cites F-12 pinned 0.3.0, now 0.4.0", detail: "Product Owner").selected()
      Row("SCR-DEF-03 · Call-time grid", subtitle: "cites UC-DEF-05 pinned 0.3.0, now 0.4.0", detail: "UX Designer")
    }
    .id("E2").callout(2, alignment: .topTrailing)
    Text("Gaps").font(.headline)
    List {
      Row("R-CAL-009 · no test case", subtitle: "CallSheet-Spec · 4 days", detail: "Spec Maintainer")
      Row("F-15 · no design item", subtitle: "CallSheet Definition", detail: "Product Owner")
    }
    .id("E3").callout(3, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Upstream change").font(.headline); IDChip(id: "F-12"); Text("AC2 changed: 1 minute → 30 seconds").font(.callout); Text("UC-DEF-05 cites F-12.AC2").font(.caption).foregroundStyle(.secondary); HStack { Button("Confirm…").buttonStyle(.borderedProminent); Button("Revise…") } }
  .padding(10).frame(width: 300).id("E4").callout(4, alignment: .topTrailing)
} terminal: {
  AgentDock()
}
```

**States.**

- state none: no suspects or gaps → "Nothing is suspect" or "Every requirement has a test case" with the date checked
- state stale: the check failed → banner with the failed command, Retry and Show log (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Mode | suspects and gaps with counts | the segmented control switches the list |
| Suspect list | the plugin's suspects | each row shows the item, the upstream item that changed, versions pinned and now, and the owner; selecting shows the comparison in the inspector |
| Gap list | requirements without tests, features without designs, issues without a governing requirement | each row shows the item, the lack, the owner and age; Accept gap records a reason |
| Inspector | the selected row's upstream change | Confirm… opens DLG-TRC-01; Revise… opens the item in its owning app (APP-7) |

</div>

**Entry and exit.**

- entry: Trace, Suspects or Gaps; a suspect row of the Inbox
- ⌘↩ opens Confirm… on the selected suspect (DLG-TRC-01)

### SCR-TRC-03 Change log { #scr-trc-03 }

**Kind:** View · **Use cases:** [UC-TRC-06](#uc-trc-06) · **Status:** stub

**Purpose.** Stub.

**Mockup.** _To draw._

**States.**

- state empty: no released changes → "No changes recorded yet"

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Change log | the change records of a tier | one row per change: ID, version, kind, IDs touched, approver; a row opens the comparison |

</div>

**Entry and exit.**

- entry: Trace, Change log

### SCR-TRC-04 Domain report { #scr-trc-04 }

**Kind:** View · **Use cases:** [UC-TRC-07](#uc-trc-07) · **Status:** stub

**Purpose.** Stub.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Domain report | a feature's components | per component: specification version, built, reviewed, verified, released |

</div>

**Entry and exit.**

- entry: Trace, Domain report

## UX requirements


