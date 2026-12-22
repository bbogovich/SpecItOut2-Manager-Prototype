---
title: "Architect: verdicts, an architect review and spec-ready"
---
# Tutorial: Architect — verdicts, an architect review and spec-ready

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-ARC (Architect) · **Journey:** JR-ARC · **Apps:** ArchItOut, SpecItOut, BuildItOut

## What you will do

You are `eli`, the architect of CallSheet, a call-sheet planner for film shoots. Its specification lives in the project CallSheet-Spec. Today the Product Owner has a design waiting for your verdict, a feature, F-15 Shot list import, flagged for architect review, and a change set that the Spec Maintainer has prepared. You work through all three in ArchItOut, with one visit to SpecItOut for the gate that belongs there.

By the end:

- the design of F-12 has your feasibility verdict and allocation, ready for the Product Owner;
- F-15's requirements are checked against the architecture, corrected once and approved;
- the specification change set for F-15 is approved and applied, and CallSheet-Spec is at 1.3.0;
- the specification is declared ready for CallSheet-macOS, and the developer's queue in BuildItOut shows F-15.

You do this in 12 steps.

!!! note "What the plugins do not have yet"
    The architect-review flag and its label (`architect-review`) do not exist in the plugins yet, nor do `sio verdict` or per-target spec-ready. Where a step needs one, it says so; the apps will compose the behaviour from the commands that exist until the plugins add them (UXQ-1).

## You need

| Item | Detail |
|---|---|
| Apps | ArchItOut for the queue, verdict, review and spec-ready; SpecItOut for the change set gate; BuildItOut only to look (no plugin needs enabling for it: it follows the project) |
| Projects | CallSheet ▸ CallSheet-Spec (a SpecItOut project: it enables the `specitout` plugin) and CallSheet-macOS (its implementation project, same plugin) |
| Role | Architect. The toolbar shows **Acting as Architect**; decisions are recorded as `human:eli` with that role |
| Time | About 30 minutes in two sittings: the verdict and review, then the change set once the Spec Maintainer has prepared it |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Give a verdict and an allocation

In three steps you read the architect queue, check the verdict the agent drafted and record it with the allocation.

### Step 1 · Open ArchItOut and read the queue

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Architect queue — ArchItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Waiting on you as Architect").font(.title2)
    List {
      Row("Verdict · F-12 design · SCR-CALL-02 Department list", subtitle: "design · 1 day · feasible drafted", detail: "verdict").selected().callout(1)
      Row("Review · F-15 Shot list import", subtitle: "flagged · impact analysis not run · 3 specification issues pending", detail: "review")
      Row("Spec-ready · F-09 Crew roster", subtitle: "applied in 1 of 2 targets", detail: "spec-ready")
      Row("Draft · A-DATA-3 Roster model", subtitle: "architecture item · drafted", detail: "item")
    }
    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    IDChip(id: "SCR-CALL-02")
    Text("Feasible, drafted by verdict-drafter").font(.caption)
    Button("Give verdict…").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["verdict-drafter · SCR-CALL-02"], lines: ["⏺ draft verdict: feasible; owner M-ROSTER"])
}
```

1. Open **ArchItOut** and choose the project **CallSheet ▸ CallSheet-Spec**. The window opens on the **Queue** view (⌘1); the toolbar shows **Acting as Architect**.
   Click the row **Verdict · F-12 design · SCR-CALL-02 Department list** (#1).
2. Read the **Evidence** inspector, then click **Give verdict…** (#2).

**Why:** The queue is everything that waits on the architect, in one list, so you do not hunt through three projects. Product Owner gates are not here: they carry the note **Open in SpecItOut for Product Owner gates**.

**What happens:** The inspector shows the drafted verdict (**Feasible, drafted by verdict-drafter**) and the feasibility evaluation opens in the content area. The verdict-drafter agent's tab is in the dock with its draft. Nothing is recorded by looking.

**Without the app:** `sio issues list --label ready` in the design project, then the `sdd-design-triage` skill with the verdict-drafter agent; the queue is composed by the app (UXQ-1).

*Use case:* UC-ARC-01, UC-ARC-04, UC-NAV-01 · *Screens:* SCR-ARC-01, SCR-ARC-02

### Step 2 · Check the drafted verdict and choose the allocation

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feasibility evaluation — ArchItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Verdict · F-12 design").font(.title3); IDChip(id: "SCR-CALL-02"); Spacer(); Button("Record verdict…").buttonStyle(.borderedProminent) }
    VStack(alignment: .leading, spacing: 4) {
      Text("Feature criteria").font(.headline)
      Row("F-12.AC1", subtitle: "Each department can have its own call time on a shoot day")
      Row("F-12.AC2", subtitle: "A department with no call time inherits the day's default")
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Drafted verdict").font(.headline)
      Text("Feasible. The department list reads M-CALL; no new component needed.").font(.callout).padding(6).border(.separator).cornerRadius(6).callout(1)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Allocation").font(.headline)
      HStack { Text("Components").font(.caption); IDChip(id: "M-ROSTER"); Button("Add component…").callout(2, alignment: .top) }
      HStack { Text("Specifications").font(.caption); Pill(text: "CallSheet-Spec", tint: "#1c7ed6") }
    }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Architecture it touches").font(.headline)
    IDChip(id: "M-ROSTER")
    IDChip(id: "A-SCHED")
    Text("Drafted by verdict-drafter").font(.caption)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["verdict-drafter · SCR-CALL-02"], lines: ["⏺ draft verdict: feasible; owner M-ROSTER"])
}
```

1. Read the **Drafted verdict** against the feature's criteria (#1).
2. Under **Allocation**, check **M-ROSTER** and click **Add component…** (#2) to add **A-SCHED**, which owns call times; **CallSheet-Spec** is already the specification.

**Why:** The verdict is a judgement you own; the agent only drafts it. The allocation says which components and specifications own the design, so later issues land in the right place.

**What happens:** Both components show as chips in the allocation pane and in the inspector's **Architecture it touches** list. **Record verdict…** is now available.

**Without the app:** read the design issue and the architecture with `sio-docs show M-ROSTER`; the allocation is written into the verdict comment.

*Use case:* UC-ARC-04 · *Screens:* SCR-ARC-02, SCR-ARC-03

### Step 3 · Record the verdict

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feasibility verdict", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Feasibility verdict").font(.title3); IDChip(id: "F-12"); Text("design").font(.caption).foregroundStyle(.secondary) }
  HStack { Text("Verdict").font(.caption); SegmentedControl(items: ["Feasible", "Feasible with conditions", "Not feasible"], selected: 0).callout(1) }
  TextEditor(text: "Reason: M-CALL holds one call time per department; the department list needs no new component.").frame(height: 60).callout(2)
  HStack { Text("Allocation").font(.caption); IDChip(id: "M-ROSTER"); IDChip(id: "A-SCHED"); Pill(text: "CallSheet-Spec", tint: "#1c7ed6") }
  Text("Recording marks the design ready for the Product Owner's approval.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("Record verdict").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. Pick **Feasible** (#1) and edit the reason so it says why (#2).
2. Click **Record verdict** (#3).

**Why:** A feasible verdict is what lets the Product Owner approve the design; an infeasible one would go back to the designer instead (UC-ARC-03).

**What happens:** A verdict comment with your alias, `human:eli`, and the allocation is written to the design issue. The design is marked ready for the Product Owner's approval, and the row leaves your queue; the Product Owner finds it in their inbox.

**Without the app:** `sio issues comment <id> --body "Verdict: feasible; owners M-ROSTER, A-SCHED"` with the `sdd-design-triage` skill; there is no `sio verdict` yet (UXQ-1).

*Use case:* UC-ARC-04, UC-ARC-03 · *Screens:* DLG-ARC-01

## Part 2 · Run the architect review of F-15

In four steps you start the review of a flagged feature, read its impact, send one correction and approve the requirements.

### Step 4 · Start the architect review of the flagged feature

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Architect queue — ArchItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Waiting on you as Architect").font(.title2)
    Pill(text: "Verdict recorded on F-12 design · now waits for the Product Owner in SpecItOut", tint: "#2f9e44")
    List {
      Row("Review · F-15 Shot list import", subtitle: "flagged · impact analysis not run · 3 specification issues pending", detail: "review").selected().callout(1)
      Row("Spec-ready · F-09 Crew roster", subtitle: "applied in 1 of 2 targets", detail: "spec-ready")
      Row("Draft · A-DATA-3 Roster model", subtitle: "architecture item · drafted", detail: "item")
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    IDChip(id: "F-15")
    Text("Flagged for architect review. Parent issue #66, 3 requirement sub-issues. The impact analysis has not run.").font(.caption)
    Button("Review").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["  no agent sessions running"])
}
```

1. Click the row **Review · F-15 Shot list import** (#1).
2. Click **Review** (#2) in the inspector.

**Why:** The Product Owner flagged F-15 for architect review: its requirements wait for you before they can go further. The review runs when you choose, not before.

**What happens:** The **Review** view (⌘2) opens on F-15 with an empty summary and **Run review**, because the impact analysis has not run. Parent issue **#66** has 3 requirement sub-issues. The architect-review flag and its label do not exist in the plugins yet, so this row is composed by the app (UXQ-1).

**Without the app:** `sdd-architect` skill in a session in CallSheet-Spec; an `sdd-architect-review` skill is not built (UXQ-1).

*Use case:* UC-ARC-06, UC-ARC-05 · *Screens:* SCR-ARC-01, SCR-ARC-04

### Step 5 · Read the impact summary, integrity checks and mapping

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Architect review — ArchItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Review", role: "Architect", selection: "Inbox", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("F-15 Shot list import").font(.title3); Pill(text: "architect review", tint: "#7048e8"); Spacer(); Button("Run review", systemImage: "play.fill").callout(1, alignment: .top) }
    VStack(alignment: .leading, spacing: 4) {
      Text("Impact on architecture and data model").font(.headline)
      Row("M-SHOT added", subtitle: "data model · Shot, ShotList")
      Row("A-IMPORT added", subtitle: "component · ShotListImporter")
    }.callout(2)
    VStack(alignment: .leading, spacing: 4) {
      Text("Integrity checks").font(.headline)
      Label("References resolve", systemImage: "checkmark.circle.fill")
      Label("Layer rule: no UI-to-data call (ShotGrid calls M-SHOT)", systemImage: "exclamationmark.triangle.fill").callout(3)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Requirements mapped onto architecture").font(.headline)
      Row("R-SHOT-001 import a shot list from CSV", subtitle: "→ A-IMPORT, M-SHOT")
      Row("R-SHOT-002 map CSV columns to shot fields", subtitle: "→ A-IMPORT")
      Row("R-SHOT-003 report rows that could not be imported", subtitle: "→ A-IMPORT")
    }
    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent) }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Parent issue").font(.headline)
    IDChip(id: "#66")
    Text("3 requirement sub-issues").font(.caption)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["architecture-reviewer · F-15"], lines: ["⏺ sdd-architect: impact on M-SHOT, A-IMPORT", "⏺ integrity: 1 warning (layer rule)"])
}
```

1. Click **Run review** (#1); watch the **architecture-reviewer · F-15** tab fill in the dock.
2. Read **Impact on architecture and data model** (#2): **M-SHOT** and **A-IMPORT** are added.
3. Read **Integrity checks**: the layer rule fails (#3). Then read **Requirements mapped onto architecture**: each of R-SHOT-001, R-SHOT-002 and R-SHOT-003 maps to **A-IMPORT**.

**Why:** The impact summary tells you what the feature adds to the architecture; the integrity checks tell you whether it stays intact; the mapping tells you every requirement lands on something.

**What happens:** The review view fills as the agent works. Reading records nothing. **Approve requirements…** is enabled now that the analysis has run, but one check fails, so you will not approve yet.

**Without the app:** `sio-docs show A-IMPORT` and `sio-docs changes 1.2.0 1.3.0 --tier specification`.

*Use case:* UC-ARC-06, UC-ARC-07 · *Screens:* SCR-ARC-04

### Step 6 · Send architecture feedback

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Architecture feedback", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Architecture feedback").font(.title3); IDChip(id: "F-15"); IDChip(id: "#66") }
  HStack { Text("About").font(.caption); Pill(text: "Layer rule: no UI-to-data call", tint: "#f08c00") }
  TextEditor(text: "ShotGrid must not call M-SHOT. Route the import through A-IMPORT and let the grid read the result.").frame(height: 70).callout(1)
  Text("The agents process this as feedback-provided and run the review again.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("Send feedback").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. In the **Review** view click **Send feedback…**; the sheet opens. Type the correction (#1).
2. Click **Send feedback** (#2).

**Why:** You challenge the proposal with a correction instead of editing the agents' drafts. The agents process it, so the change stays theirs and the record stays honest.

**What happens:** The sheet closes. The sub-issues carry `feedback-provided` and the agents run the review again; the dock tab shows the work. When the second run finishes, both integrity checks pass and the mapping is unchanged.

**Without the app:** `sio issues comment 66 --body "…"`, then `sio issues label 66 --set feedback-provided`.

*Use case:* UC-ARC-08 · *Screens:* DLG-ARC-03, SCR-ARC-04

### Step 7 · Approve the requirements

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Architect review gate").font(.title3); IDChip(id: "F-15"); Text("Shot list import").font(.headline) }
  Text("Written by agents spec-author and architecture-author · reviewed by architecture-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Impact: M-SHOT added, A-IMPORT added; no existing component changed").font(.caption)
    Text("Integrity checks: 2 of 2 pass (layer rule fixed on the second run)").font(.caption)
    Text("Mapping: R-SHOT-001, R-SHOT-002, R-SHOT-003 each map to A-IMPORT").font(.caption)
    Text("Bound to hash 9b41c07e5a3d").font(.caption).foregroundStyle(.secondary)
  }.padding(8).border(.separator).cornerRadius(6).callout(1)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· move the 3 requirements and the architecture change to ready").font(.caption)
    Text("· remove the architect-review flag from F-15").font(.caption)
    Text("· let the Spec Maintainer prepare the change set").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Architect") { Text("Architect") }.labelsHidden() }
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. Click **Approve requirements…** in the Review view (⌘↩). Read the **Evidence** (#1): impact, checks and mapping, bound to a hash.
2. Click **Approve** (#2) (⌘↩).

**Why:** The gate sheet is the same sheet for every decision: evidence first, consequences second, then your decision, recorded as you. Agents cannot open it for you.

**What happens:** The decision is recorded on #66 and its sub-issues with `human:eli` and the role Architect. The requirements and the architecture change move to ready. The architect-review flag is removed; that flag and label are not in the plugins yet (UXQ-1), so today the record is the `approved` label alone.

**Without the app:** `sio issues label <id> --set approved --actor human:eli` for each requirement issue.

*Use case:* UC-ARC-15, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-ARC-04

## Part 3 · Approve the specification change set

In three steps you follow the inbox into SpecItOut and approve the change set the Spec Maintainer prepared.

### Step 8 · Follow the inbox row into SpecItOut

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — ArchItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Architect").font(.title2); Text("1 decision").font(.callout).foregroundStyle(.secondary) }
    List {
      Section("CallSheet-Spec") {
        Row("Approve · Change set for F-15", subtitle: "specification · waiting 20 min · spec-reviewer passed 3 of 3", detail: "SpecItOut").selected().callout(1)
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-15"); IDChip(id: "#70"); Pill(text: "ready", tint: "#f08c00") }
    Text("3 drafts ready, check clean. Approving moves the specification from 1.2.0 to 1.3.0.").font(.caption)
    Button("Open in SpecItOut").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["  no agent sessions running"])
}
```

1. Later, open **Inbox** (⇧⌘I) in ArchItOut and select **Approve · Change set for F-15** (#1). The row's app is **SpecItOut**.
2. Click **Open in SpecItOut** (#2).

**Why:** The Spec Maintainer has prepared the change set from your approved requirements. That gate belongs to SpecItOut, so ArchItOut hands you over instead of deciding it.

**What happens:** ArchItOut builds a deep link (`specitout://open?project=CallSheet-Spec&id=…`) carrying the workspace, project, item and your role. SpecItOut comes to the front on the change set, in the **Specify** view. ArchItOut stays open where you left it; ⌘[ in SpecItOut returns.

**Without the app:** `sio issues list --label ready` in CallSheet-Spec, then `sio change validate 70`.

*Use case:* UC-NAV-02, UC-NAV-11 · *Screens:* SCR-SHELL-06

### Step 9 · Review the change set against its base

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Architect", selection: "  Specification 1.2.0", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-15").font(.title2)
      Pill(text: "ready for approval", tint: "#f08c00")
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Approve change set…").buttonStyle(.borderedProminent).callout(3, alignment: .top)
    }
    HStack(alignment: .top, spacing: 10) {
      List {
        Row("R-SHOT-001 new", subtitle: "5 clauses · 3 test cases", detail: "ready").selected().callout(1)
        Row("R-SHOT-002 new", subtitle: "4 clauses · 2 test cases", detail: "ready")
        Row("R-SHOT-003 new", subtitle: "3 clauses · 2 test cases", detail: "ready")
      }.frame(width: 300)
      VStack(alignment: .leading, spacing: 6) {
        HStack { IDChip(id: "R-SHOT-001"); Text("Base 1.2.0 → draft").font(.caption).foregroundStyle(.secondary) }
        Text("+ C1: The app imports a shot list from a CSV file chosen by the person.").font(.caption).foregroundStyle("#2f9e44")
        Text("+ C2: Each CSV row becomes one shot in the shot list.").font(.caption).foregroundStyle("#2f9e44")
        Text("+ TC-SHOT-001: A file with 12 rows creates 12 shots.").font(.caption).foregroundStyle("#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).callout(2)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    Text("spec-reviewer: passed 3 of 3").font(.caption)
    Text("Check: clean").font(.caption)
    Text("Will become suspect: SCR-14").font(.caption).foregroundStyle(.secondary)
    Button("Comment…")
  }
  .padding(10).frame(width: 250)
} terminal: {
  AgentDock(tabs: ["Spec author · F-15", "Terminal"], lines: ["⏺ sio change validate 70", "  ✓ 3 drafts valid"])
}
```

1. Select **R-SHOT-001 new** (#1) and read the diff in the right pane (#2): additions have a **+** sign as well as colour.
2. Check the other two rows, then click **Approve change set…** (#3) (⌘↩).

**Why:** You approve the three drafts as one decision, so read each against the base specification 1.2.0. The reviewer's pass and the clean check are the evidence next to it.

**What happens:** The gate sheet (next step) opens over the window. The **Evidence** inspector shows what will become suspect (**SCR-14**). **Approve change set…** is shown to you because you act as Architect; for anyone else the button is absent and the header says why.

**Without the app:** `sio change validate 70`, then reading the drafts with `sio-docs show R-SHOT-001`.

*Use case:* UC-SPEC-04 · *Screens:* SCR-SPEC-03

### Step 10 · Approve the specification change set

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Specification change set gate").font(.title3); IDChip(id: "F-15"); Text("Shot list import").font(.headline) }
  Text("Drafted by agent spec-author · passed by spec-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("R-SHOT-001 new · 5 clauses · 3 test cases").font(.caption)
    Text("R-SHOT-002 new · 4 clauses · 2 test cases").font(.caption)
    Text("R-SHOT-003 new · 3 clauses · 2 test cases").font(.caption)
    Text("Check clean · bound to hash c5d20a91f7e4").font(.caption).foregroundStyle(.secondary)
    Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus")
  }.padding(8).border(.separator).cornerRadius(6).callout(1)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· label 3 issues approved, one decision each").font(.caption)
    Text("· move CallSheet-Spec from 1.2.0 to 1.3.0 when applied").font(.caption)
    Text("· raise SCR-14 as a suspect; tell the CallSheet-macOS target").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Architect") { Text("Architect") }.labelsHidden() }
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. Read the **Evidence** and the **Approving will** list (#1).
2. Click **Approve** (#2) (⌘↩).

**Why:** This is the Specify gate and only the Architect decides it. The sheet states the consequences first: the new version, the suspects raised and the target that will be told.

**What happens:** Each of the three issues is labelled `approved` by `human:eli`, one decision per issue. An apply entry is queued for each and the sdd-apply agent starts; its tab appears in the dock. The change records are written, the version moves to **1.3.0**, the site is rebuilt, the branch is merged and the issues close. The inbox row leaves every app.

**Without the app:** `sio issues label 71 --set approved --actor human:eli` (and 72, 73), then `sio issues enqueue --action apply 71` with the `sdd-apply` skill, or `sio change apply 70 --bump minor --summary "Shot list import"`.

*Use case:* UC-SPEC-04, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-SPEC-03

## Part 4 · Declare spec-ready and hand off

In two steps you declare the specification ready and see the developer's queue receive F-15.

### Step 11 · Declare the specification ready

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Declare spec-ready — ArchItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "ArchItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Queue", "Review", "Architecture", "Watch"], view: "Queue", role: "Architect", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Waiting on you as Architect").font(.title2)
    List {
      Row("Spec-ready · F-15 Shot list import", subtitle: "applied in 1 of 2 targets", detail: "spec-ready").selected().callout(1)
    }
    VStack(alignment: .leading, spacing: 8) {
      Text("Declare spec-ready").font(.headline)
      HStack { Toggle("CallSheet-macOS", isOn: true).callout(2); Text("R-SHOT-001…003 applied in 1.3.0").font(.caption).foregroundStyle(.secondary) }
      HStack { Toggle("CallSheet-iOS", isOn: false); Text("not applied there yet").font(.caption).foregroundStyle("#e03131") }
      HStack { Spacer(); Button("Cancel"); Button("Declare spec-ready").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
    }.padding(12).border(.separator).cornerRadius(8)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    IDChip(id: "F-15")
    Text("Applied in CallSheet-Spec 1.3.0, change records written.").font(.caption)
    Button("Declare spec-ready…").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["sdd-apply · F-15"], lines: ["⏺ sio change apply 70 --bump minor", "  ✓ specification 1.3.0, site rebuilt"])
}
```

1. Back in ArchItOut, select the row **Spec-ready · F-15 Shot list import** (#1).
2. In the sheet, tick **CallSheet-macOS** (#2). **CallSheet-iOS** cannot be ticked: the requirements are not applied there.
3. Click **Declare spec-ready** (#3).

**Why:** Spec-ready is yours, per target, once the requirements are applied there. SpecItOut only shows the declaration; it does not make it.

**What happens:** Spec-ready is recorded for CallSheet-macOS with `human:eli`. F-15 stays in your queue until the second target is applied and declared.

**Without the app:** `sio handoff --to <path>` then a person labels the issue with `sio issues label`; per-target spec-ready needs a client command not yet in the plugins (UXQ-1).

*Use case:* UC-ARC-10 · *Screens:* SCR-ARC-01, DLG-ARC-04

### Step 12 · See BuildItOut's queue fill

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue by work item — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Architect", selection: "CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Queue").font(.title2)
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-15"); Text("Shot list import").font(.headline)
        Pill(text: "spec-ready", tint: "#2f9e44")
        Spacer()
        Button("Decompose").buttonStyle(.borderedProminent).callout(2, alignment: .top)
      }
      Text("Declared spec-ready by eli for CallSheet-macOS. No implementation issues yet.").font(.callout).padding(6).border(.separator).cornerRadius(6).callout(1)
    }
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) { IDChip(id: "F-12"); Text("Call times per department").font(.headline); Text("6 issues · 1 in-progress · 4 ready").font(.caption).foregroundStyle(.secondary) }
      List {
        Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · high · wave 2 · in-progress", detail: "Open session")
        Row("#58 Export the call sheet to PDF", subtitle: "R-CAL-010 · medium · ready, waits for #41", detail: "Wait for #41")
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-15 Shot list import").font(.headline)
    Text("Requirements R-SHOT-001, R-SHOT-002, R-SHOT-003 at 1.3.0").font(.caption)
    Text("The queue-analyst agent files the batch when the developer decomposes.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Terminal"])
}
```

1. Open **BuildItOut** from the inbox or the Dock; it opens on **CallSheet-macOS**. Read the new work item **F-15 Shot list import** (#1) with the pill **spec-ready**.
2. The developer clicks **Decompose** (#2); you do not need to.

**Why:** This is the hand-off: from here the developer's queue, not yours, drives the work. You see it arrive so you know the specification was taken up.

**What happens:** F-15 appears as a work item, spec-ready and with no implementation issues. When the developer decomposes it, the queue-analyst agent files a batch of issues in dependency order for the developer to accept. Your journey ends here; questions the build raises about the specification come back to you through your inbox.

**Without the app:** `sio issues list --label ready` in CallSheet-macOS, then the queue-analyst agent decomposes the work item in a session.

*Use case:* UC-IMPL-01, UC-NAV-11 · *Screens:* SCR-IMPL-01

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | The journey names UC-ARC-04 for the architect review, but in the design UC-ARC-04 is the design verdict and the review is UC-ARC-06, UC-ARC-07 and UC-ARC-15. The example queue also shows F-12 as the flagged feature; this tutorial uses F-15 for the review so F-12 can be the design verdict. | Minor | Align the journey table with the use-case numbers and use one feature per role in the queue mockup. | Open — design gap |
| 2 | The feasibility evaluation (SCR-ARC-02) and the allocation pane (SCR-ARC-03) are stubs. The picture shows what UC-ARC-04 implies: design, criteria, drafted verdict, architecture touched, allocation. | Major | Draw SCR-ARC-02 and SCR-ARC-03; decide whether the allocation is one pane or a step of the verdict sheet. | Open — design gap |
| 3 | DLG-ARC-01 is a stub; its fields (verdict choice, reason, allocation chips) are implied. Nothing says what the architect sees when the design is not feasible except that DLG-ARC-02 returns it. | Major | Draw DLG-ARC-01 and DLG-ARC-02, with the infeasible path. | Open — design gap |
| 3 | Recording a verdict makes the design ready for the Product Owner, but the architect never sees that the Product Owner has picked it up. | Minor | Show the design's next state on the queue row (“waits for the Product Owner”) until it is decided. | Open — design gap |
| 4, 7 | The architect-review flag and `architect-review` label are not in the plugins, so the app cannot list flagged features reliably, and “remove the flag” has no command. | Major | Add the flag and label to the plugins, and `sio verdict`. | Open — UXQ-1 |
| 5 | A review run can take minutes. The view says **Run review** and shows progress in the dock, but nothing tells the architect that closing the window keeps the agent running. | Minor | Show “runs in the background; the inbox will tell you” on the running state, and an inbox row when it ends. | Open — design gap |
| 5 | The mapping marks a requirement mapped to nothing, but the integrity check list shows only passing or failing: a new user cannot tell a failing check from a warning. | Minor | Give each check a severity word, not only an icon, and say which can be overridden. | Open — design gap |
| 6 | DLG-ARC-03 is a stub. Whether feedback is on one check, one requirement or the whole review is not stated. | Major | Draw DLG-ARC-03 with its target selector. | Open — design gap |
| 7 | UC-ARC-15 allows a recorded override with a reason when a check fails. The gate sheet has no field for it; the reason would go in the comment, which is only required for the other decisions. | Minor | Show **Approve anyway** with a required reason when a check fails. | Open — design gap |
| 8 | The deep link's destination (the change set row) is stated, but the design does not say whether the sheet opens at once or the change set is shown first. | Minor | State it; this tutorial shows the change set first. | Open — design gap |
| 9 | UC-SPEC-04 requires the architect-review approval in ArchItOut first for a flagged feature, but SpecItOut does not say so on the change set; a person who skips the review sees no warning. | Minor | Show “Architect review approved on date” in the evidence, or the reason approval is blocked. | Open — design gap |
| 11 | DLG-ARC-04 is a stub: how targets are listed, and what a non-applied target looks like, are implied. This tutorial invents CallSheet-iOS as a second target to show the blocked case. | Major | Draw DLG-ARC-04; define where targets come from (UXQ-1). | Open — design gap |
| 12 | Whether decomposition starts automatically on spec-ready or only when the developer clicks **Decompose** is not stated, so “the queue fills” is ambiguous. | Major | Decide it in UC-IMPL-01 and say it on the declaration sheet. | Open — design gap |

## Screens that worked well

- **Architect queue (SCR-ARC-01):** one list for verdicts, reviews, spec-ready and architecture drafts, with the pending issue count and “analysis not run” right in the row, and the note that Product Owner gates open in SpecItOut.
- **Architect review (SCR-ARC-04):** impact, integrity checks and the requirement mapping on one page, so the architect reads one view before approving.
- **Gate decision (DLG-GATE-01):** the same sheet for the architect gate and the change set gate; evidence first, consequences second, the role named.
- **Change set review (SCR-SPEC-03):** the diffs use text signs as well as colour and the evidence column lists what will become suspect.
