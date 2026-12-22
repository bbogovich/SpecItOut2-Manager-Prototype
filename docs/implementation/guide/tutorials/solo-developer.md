---
title: "Solo developer: one day in every role"
---
# Tutorial: Solo developer — one day in every role

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-SOLO · **Journey:** JR-SOLO · **Apps:** SpecItOut, BuildItOut, VibeItOut

## What you will do
You are `hal`, the only developer on **CallSheet**, a call-sheet app for film crews, and on **ShotList-Prototype**, a throwaway prototype of its shot list. You hold every role: Product Owner, Architect, Developer and Prototyper. There is no one to hand work to, so the suite has to make the hand-offs cheap. This tutorial follows one day, from the first coffee to the last note, and shows the three apps working as one: the same workspace, the same inbox and the same agent dock in each, with **Acting as** changing what you decide and deep links carrying you between apps.

By the end, you will have:

- opened the day from yesterday's re-entry note and seen every decision waiting on you, in every role and every app, in one inbox;
- approved feature F-12 as Product Owner and its specification change set as Architect, each recorded in its own role;
- opened BuildItOut from an inbox row, accepted the batch and started the queue, then come back with **Back** (⌘[) to find BuildItOut's agent sessions still in SpecItOut's agent dock;
- answered a waiting agent from SpecItOut, turned a marked passage of the specification into a clarification, and answered a prototype's parked question in VibeItOut;
- jumped to an item with quick open, and ended the sitting with a drafted re-entry note and captured findings

in 16 steps.

## You need
| Item | Detail |
|---|---|
| Apps | SpecItOut (the hub; the project enables the `specitout` plugin), BuildItOut (also `specitout`, for the SpecItOut project **CallSheet-macOS**) and VibeItOut (the `vibeitout` plugin, for **ShotList-Prototype**). A project enables exactly one of the two plugins. |
| Projects | One workspace holding the product **CallSheet** (definition, design, **CallSheet-Spec**, **CallSheet-macOS**) and the prototype **ShotList-Prototype**. Feature F-12 is at `ready`; its change set is ready; a batch of four issues waits; the prototype's run parked #44. |
| Role | You hold Product Owner, Architect and Developer in CallSheet, and Prototyper in ShotList-Prototype. **Acting as** lists exactly these; the alias `hal` is recorded on every decision. |
| Time | About 40 minutes of your attention. The agents work in between. |

## Reading the screens
Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Start the day: the note and the inbox
In three steps you pick up where yesterday ended and see everything that waits on you, whichever role or app it belongs to.

### Step 1 · Open SpecItOut and read yesterday's note

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Re-entry note", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("Start sitting · CallSheet").font(.title3)
  Text("Last note, hal, Thursday 17:40").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Where things stood: F-12 drafted and reviewed; change set for F-12 ready; batch of four issues filed by queue-analyst.").font(.callout)
    Text("What was next: Approve F-12, then the change set. Accept the batch. Answer #44 in the prototype.").font(.callout)
    Text("Open questions: Should a department with no call time inherit the day's default? (R-CAL-004)").font(.callout)
  }.padding(8).border(.separator).cornerRadius(6).callout(1)
  Text("Since then: 3 sessions ran overnight, 11 checks passed, 4 decisions now wait.").font(.caption)
  HStack { Spacer(); Button("Continue  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Open **SpecItOut**. The workspace opens as you left it, and the **Re-entry note** sheet shows the note you wrote last night (#1).
2. Read where things stood, what was next and the open question, then click **Continue** or press ⌘↩ (#2).

**Why:** You work alone, so the only thing that remembers what you were doing is the note you left. Reading it first costs a minute and saves the half hour of working out where you were.

**What happens:** The sheet closes and the window shows the last view of each project. Opening a workspace starts a sitting; the note appears once per sitting, in any app. With no earlier note the window would open at the Inbox without a sheet.

**Without the app:** `sio-vault context` at the start of a session shows the vault's state and the last captured note.

*Use case:* UC-NAV-05 · *Screens:* DLG-SHELL-04

### Step 2 · See every decision, in every role and every app

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox, all my roles — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "All my roles", selection: "Inbox", inbox: 4) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as All my roles").font(.title2); Text("4 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down").callout(1, alignment: .top) }
    Text("Ran while you were away: 3 sessions, 11 checks passed, 4 decisions now wait").font(.caption).padding(6).border(.separator).cornerRadius(6)
    List {
      Section("CallSheet definition") {
        Row("Approve · F-12 Call times per department", subtitle: "feature · Product Owner · waiting 2 days · chain of 2", detail: "SpecItOut").selected().callout(2)
      }
      Section("CallSheet-Spec") {
        Row("Approve change set for F-12", subtitle: "Architect · waiting 1 day", detail: "SpecItOut")
      }
      Section("CallSheet-macOS") {
        Row("Accept batch · F-12 Call times per department", subtitle: "Developer · 4 issues from queue-analyst · waiting 1 day", detail: "BuildItOut")
      }
      Section("ShotList-Prototype") {
        Row("Answer · #44 Filter by crew member", subtitle: "Prototyper · needs-clarification · waiting 3 h", detail: "VibeItOut")
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "ready", tint: "#f08c00") }
    Text("Definition review: 4 checks passed. Approving makes F-12 defined and raises 2 suspects on designs.").font(.caption)
    Button("Diff against 0.4.0  ⌘D")
    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Run · ShotList", "Terminal"], lines: ["⏺ Running tests: swift test --filter CallTimeGridTests", "  ✓ 9 passed"])
}
```

1. Open the **Inbox** (⇧⌘I, the home view of every app) and, in the header, choose **All my roles** (#1).
2. Select the first row, **Approve · F-12 Call times per department** (#2). The inspector shows its evidence.

**Why:** As the only person on the project you are every role's inbox. Seeing all four decisions at once, each marked with its role and the app that owns it, lets you plan the order of the day instead of discovering it.

**What happens:** The Inbox lists the decisions grouped by project, oldest waiting first. Each row names its kind, its ID chip, its role, its age and its owning app: two belong to SpecItOut, one to BuildItOut and one to VibeItOut. The digest strip says what ran while you were away. The inspector shows the evidence of the selected row.

**Without the app:** `sio issues list --label ready` and `vio issues list --label needs-clarification`, once per project; there is no single command for the whole workspace (UXQ-1).

*Use case:* UC-NAV-02, UC-NAV-01, UC-NAV-10 · *Screens:* SCR-SHELL-06, SCR-SHELL-04

### Step 3 · Act as Product Owner

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Acting as", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 8) {
  Text("Acting as in CallSheet").font(.caption).foregroundStyle(.secondary)
  List {
    Row("Product Owner", subtitle: "Define gate, acceptance, go or no-go", detail: "1").callout(1)
    Row("Architect", subtitle: "Specify gate, verdicts, code reviews to waive", detail: "1")
    Row("Developer", subtitle: "Batches, questions from agents, code reviews", detail: "1")
    Row("✓ All my roles", subtitle: "4 decisions, each marked with its role").selected()
  }
  Divider()
  Text("Changing the role changes the Inbox, the default view and the decision controls. Your decisions are recorded in this role.").font(.caption).foregroundStyle(.secondary)
}
.padding(12).frame(width: 380)
```

1. Click **Acting as** in the toolbar (or press ⌥⌘R) and choose **Product Owner** (#1).

**Why:** The role is a focus, not a permission: you can only choose roles you hold, and each decision is recorded in the role you act in. Choosing one narrows the window to what that role does.

**What happens:** The window switches to the Product Owner's default place, Define, and the Inbox lists only what waits on that role: **Approve · F-12**. Controls for other roles' decisions disappear. The role stays with this window and is remembered for the project.

**Without the app:** The plugins have no role switch; a decision names its role in the comment the app writes (UXQ-1). Roles come from `.specitout/sdd.json`.

*Use case:* UC-NAV-01 · *Screens:* DLG-SHELL-02, SCR-SHELL-01

## Part 2 · Decide as Product Owner, then as Architect
In three steps you approve the feature and its specification change set, each in the role that owns the gate.

### Step 4 · Approve feature F-12 in the gate sheet

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision — Define", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Define gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("Step 1 of 2").font(.caption).foregroundStyle(.secondary) }
  Text("Written by agent definition-author · reviewed by definition-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Diff against 0.4.0: 1 feature added, 3 acceptance criteria").font(.caption)
    Text("Review report: 4 checks passed, 0 findings").font(.caption)
    Text("Bound to hash 3e07e97d44d5").font(.caption).foregroundStyle(.secondary)
    Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus").callout(1, alignment: .top)
  }.padding(8).border(.separator).cornerRadius(6)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· make F-12 defined and raise 2 suspects on designs").font(.caption)
    Text("· queue the design of F-12 for the designer").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner") }.labelsHidden().callout(2) }
  HStack(spacing: 6) { Text("Then:").font(.caption); Pill(text: "1 Define", tint: "#7048e8"); Pill(text: "2 Change request F-9.CR-1", tint: "#868e96"); Button("Stop here") }
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. With the row **Approve · F-12** selected, press **Decide…** (⌘↩). Read the evidence; **Open diff** (⌘D) shows the change in full (#1).
2. Check that **Acting as** reads **Product Owner** (#2).
3. Click **Approve** (⌘↩) (#3). The sheet then moves to step 2 of 2, the design gate of F-12; click **Stop here**, because the designer's work has not started.

**Why:** The same sheet decides every gate. You see what the agents produced, what approving will change and which role you decide in, so that being the author, reviewer and approver at once still leaves an honest record. Agents never approve: only this sheet can.

**What happens:** F-12 is labelled `approved` with `human:hal` and the role Product Owner, bound to the hash you saw. An apply entry is queued and the definition version will move; the hand-off files a design issue and a specification issue. The row leaves the inbox of every app. The chain's second gate stays in the Inbox.

**Without the app:** `sio issues label <n> --set approved --actor human:hal`, then the stage's apply step (`sio change apply`).

*Use case:* UC-GATE-01, UC-DEF-04, UC-NAV-08 · *Screens:* DLG-GATE-01

### Step 5 · Switch to Architect and open the change set

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Architect", selection: "  Specification 1.2.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-12").font(.title2)
      Pill(text: "ready for approval", tint: "#f08c00")
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Approve change set…").buttonStyle(.borderedProminent).callout(2, alignment: .top)
    }
    HStack(alignment: .top, spacing: 10) {
      List {
        Row("R-CAL-004 revision", subtitle: "3 clauses changed · 2 test cases", detail: "ready").selected()
        Row("R-CAL-009 new", subtitle: "5 clauses · 3 test cases", detail: "ready")
        Row("R-CAL-010 new", subtitle: "4 clauses · 2 test cases", detail: "ready")
      }.frame(width: 300)
      VStack(alignment: .leading, spacing: 6) {
        HStack { IDChip(id: "R-CAL-004"); Text("Base 1.2.0 → draft").font(.caption).foregroundStyle(.secondary) }
        Text("− C2: The calendar stores one call time for each shoot day.").font(.caption).foregroundStyle("#e03131")
        Text("+ C2: The calendar stores one call time for each department on a shoot day.").font(.caption).foregroundStyle("#2f9e44")
        Text("+ TC-CAL-011: A department with no call time inherits the day's default.").font(.caption).foregroundStyle("#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    Text("spec-reviewer: passed 3 of 3").font(.caption)
    Text("Check: clean").font(.caption)
    Text("Will become suspect: SCR-12, TC-MAC-30").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 250)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Run · ShotList", "Terminal"], lines: ["⏺ Running tests: swift test --filter CallTimeGridTests", "  ✓ 9 passed"])
}
```

1. Click **Acting as** (⌥⌘R) and choose **Architect** (#1).
2. In the Inbox, select **Approve change set for F-12** and press **Return** to open it in the **Specify** view. Read the drafts against their base (R-CAL-004 shows the changed clause), then click **Approve change set…** (#2).

**Why:** The Architect gate is a different decision from the Product Owner's: it asks whether the specification is sound, not whether the feature is wanted. Switching role in the same window means no second login, window or app.

**What happens:** The window changes to the Architect's inbox and the Specify view. The **Approve change set…** button is shown because you act as Architect; as Product Owner you would have seen the reason it is hidden. The inspector lists the reviewer's report, the check result and the items that will become suspect.

**Without the app:** `sio change validate <n>` shows the checker's findings; the gate itself is `sio issues label <n> --set approved --actor human:hal` on each issue of the set.

*Use case:* UC-NAV-01, UC-SPEC-04 · *Screens:* DLG-SHELL-02, SCR-SPEC-03

### Step 6 · Approve the change set

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision — Specify", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Specification change set").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline) }
  Text("Written by agent spec-author · reviewed by spec-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("3 items: R-CAL-004 revised, R-CAL-009 and R-CAL-010 new").font(.caption)
    Text("Review report: 3 of 3 passed. Checker: clean").font(.caption)
    Text("Bound to hash 91ac07be2210").font(.caption).foregroundStyle(.secondary)
  }.padding(8).border(.separator).cornerRadius(6)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· write change records and move the specification from 1.2.0 to 1.3.0").font(.caption)
    Text("· raise suspects on SCR-12 and TC-MAC-30").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Architect") { Text("Architect") }.labelsHidden().callout(1) }
  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 40)
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. In the gate sheet, check that **Acting as** reads **Architect** (#1).
2. Click **Approve** (⌘↩) (#2).

**Why:** One decision covers the whole set. The sheet names the version it will move and the items that will become suspect, so you know what you are signing.

**What happens:** The app labels each issue of the change set `approved` with `human:hal` and the role Architect, one decision per issue. Apply runs in an agent session in the dock; the specification version moves to 1.3.0 and the row leaves the Inbox. The hand-off may release implementation work, which is what the next step is about.

**Without the app:** `sio issues label <n> --set approved --actor human:hal` for each issue, then `sio change apply`.

*Use case:* UC-SPEC-04, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-SPEC-03

## Part 3 · Cross to BuildItOut and back
In four steps you hand one row to the app that owns it, start the queue there, and return to find your agents still in view.

### Step 7 · Open the row in BuildItOut

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox, Developer — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Developer", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Developer").font(.title2); Text("1 decision").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }
    List {
      Section("CallSheet-macOS") {
        Row("Accept batch · F-12 Call times per department", subtitle: "batch of 4 issues from queue-analyst · waiting 1 day", detail: "BuildItOut").selected().callout(1)
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-12"); Text("owned by BuildItOut").font(.caption) }
    Text("queue-analyst: no open questions. #40, #41, #57, #58 cite their requirements; dependencies form a chain.").font(.caption)
    Button("Open in BuildItOut  ⌥⌘O").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Run · ShotList", "Terminal"], lines: ["⏺ vio run play --issue 12"])
}
```

1. Choose **Acting as ▸ Developer** (⌥⌘R), then select the row **Accept batch · F-12**; its owning app, **BuildItOut**, is named on the row (#1).
2. Click **Open in BuildItOut** (⌥⌘O) (#2).

**Why:** A decision is taken in the app that owns it. SpecItOut shows you the evidence but the queue lives in BuildItOut, so the row hands you over instead of pretending to do the work here.

**What happens:** SpecItOut builds a `builditout://open?…` deep link with the workspace, project, ID and your acting role, and BuildItOut comes to the front on that item, showing the same workspace, the same inbox and the same agent dock. SpecItOut stays open where you left it and shows the item as being worked on in BuildItOut. If BuildItOut were not installed, the item would open here read-only with the terminal command that does the work.

**Without the app:** Open the project folder in a terminal and run the stage's skill, for example `sio issues list --label ready` and then the batch's plan command.

*Use case:* UC-NAV-11, UC-NAV-02 · *Screens:* SCR-SHELL-06, SCR-SHELL-01

### Step 8 · Accept the batch and start the queue

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "  CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Queue").font(.title2)
      Spacer()
      HStack(spacing: 6) {
        Button("Add task", systemImage: "plus")
        Button("Run next", systemImage: "play.fill")
        Button("Start queue", systemImage: "forward.fill").buttonStyle(.borderedProminent).callout(2, alignment: .top)
      }
    }
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-12"); Text("Call times per department").font(.headline)
        Spacer()
        Button("Accept batch…").buttonStyle(.borderedProminent).callout(1, alignment: .top)
      }
      Text("Batch of 4 issues filed by queue-analyst, not accepted").font(.callout).padding(6).border(.separator).cornerRadius(6)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Accept batch for F-12").font(.headline)
    Text("Planning these issues puts them in the queue. It does not approve them.").font(.caption).foregroundStyle(.secondary)
    Text("#40 Add call-time model · wave 1").font(.caption)
    Text("#41 Add call-time grid · wave 2").font(.caption)
    Text("#57 Departments without a call time · wave 2").font(.caption)
    Text("#58 Export the call sheet to PDF · wave 3").font(.caption)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Run · ShotList", "Terminal"], lines: ["⏺ vio run play --issue 12"])
}
```

1. BuildItOut opens on **Queue** (⌘1). Click **Accept batch…** on F-12's band; the sheet lists #40, #41, #57 and #58 with the queue-analyst's statement. Click **Accept batch** (#1).
2. Click **Start queue** (#2). For each issue the app opens **Start agent session** with the skill, the project folder, the permission mode and the model; click **Start**.

**Why:** Accepting a batch only plans the issues; it is not an approval, and the sheet says so. Starting the queue then gives each issue its own fresh agent session, one issue per clean session, stopping at the first question or failure.

**What happens:** The four issues are planned in dependency order and a comment records that `hal` accepted them. The first session, **Implementer · #40**, appears as a tab in BuildItOut's agent dock and in the **Agents** section of the sidebar with a green dot; the Start queue button reads **Running · stops at first question**.

**Without the app:** `sio issues dispatch <id>`, then in the project folder `claude` running the sdd-implement skill with the issue and run ids from the hand-off.

*Use case:* UC-IMPL-02, UC-IMPL-03 · *Screens:* SCR-IMPL-01, DLG-IMPL-01, DLG-SESS-01

### Step 9 · Go back and find your agents still there

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Back to SpecItOut — agent dock", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Architect", selection: "  Specification 1.2.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("Change set for F-12").font(.title2); Pill(text: "approved", tint: "#2f9e44"); Text("1.2.0 → 1.3.0 applying").font(.caption).foregroundStyle(.secondary) }
    Text("The window is where you left it. BuildItOut is open, working on F-12's batch.").font(.callout).foregroundStyle(.secondary)
    HStack(spacing: 6) { Button("Back  ⌘[", systemImage: "chevron.backward").callout(1, alignment: .top); Button("Forward  ⌘]", systemImage: "chevron.forward") }
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Implementer · #40", "Run · ShotList", "Terminal"], lines: ["⏺ swift test --filter CallTimeModelTests", "  ✓ 6 passed", "  Hosted by BuildItOut"]).callout(2)
}
```

1. In BuildItOut press **⌘[** (Back), or choose SpecItOut in the Dock (#1).
2. Look at the **agent dock** (⌃`) and the **Agents** section of the sidebar (#2).

**Why:** Sessions belong to the workspace, not to an app. Crossing apps must not mean losing sight of the work you just started.

**What happens:** SpecItOut returns to the change set exactly as you left it. The dock still shows **Implementer · #40**, with a banner "Hosted by BuildItOut"; the session carries on if BuildItOut quits. Selecting its tab attaches this window to the same session with its scrollback. Your place in both apps is remembered, and ⌘] goes forward again.

**Without the app:** Open the same terminal session, or `claude --resume <session id>` in the project folder.

*Use case:* UC-NAV-11, UC-SESS-04, UC-SESS-02 · *Screens:* SCR-SESS-01, SCR-SESS-02, SCR-SHELL-01

### Step 10 · Answer an agent that waits for you

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "An agent waits — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "All my roles", selection: "Inbox", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as All my roles").font(.title2); Text("3 decisions").font(.callout).foregroundStyle(.secondary) }
    List {
      Section("ShotList-Prototype") {
        Row("Agent waiting · Run · ShotList", subtitle: "asks for permission to run a command · waiting 1 min", detail: "VibeItOut").selected().callout(1)
      }
      Section("CallSheet-Spec") {
        Row("Approve change set for F-12", subtitle: "done in step 6", detail: "SpecItOut")
      }
    }
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  VStack(alignment: .leading, spacing: 4) {
    HStack(spacing: 8) { Circle().fill("#f08c00").frame(width: 8, height: 8); Text("Run · ShotList").font(.caption).bold(); Text("Waiting for you. Claude asks for permission to run a command; answer in the terminal below.").font(.caption) }
    TerminalPane(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"]).callout(2)
  }.padding(6)
}
```

1. A **Run · ShotList** dot is flashing amber in the sidebar, the dock and the Dock icon badge. Click the Inbox row **Agent waiting · Run · ShotList** (#1).
2. The dock opens on that session with the terminal focused. Read the prompt and type your answer in the terminal (#2).

**Why:** The session belongs to VibeItOut, but it is waiting for you now, wherever you happen to be. Any app can attach to it, and the app never answers a permission or trust prompt for you.

**What happens:** The dock selects the **Run · ShotList** tab and the banner reads "Waiting for you". After your answer the hook reports working, the dot turns green and the row leaves every app's Inbox. Nothing is recorded in the project; Claude records the answer in its own transcript.

**Without the app:** Answer in the terminal where the session runs; for a delegated run stopped at `needs-input`, `sio-delegate answer <id> --answer-file answer.md`.

*Use case:* UC-SESS-03, UC-SESS-04 · *Screens:* SCR-SESS-01, SCR-SHELL-06

## Part 4 · Read, mark and answer
In three steps you turn a doubt about the specification into a clarification, then answer a prototype's question in the app that owns it.

### Step 11 · Mark a passage and file it as a clarification

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Annotation composer", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("Annotate passage").font(.title3).bold()
  VStack(alignment: .leading, spacing: 2) {
    Text("Specification 1.2.0 · call-times.md line 14").font(.caption).foregroundStyle(.secondary)
    Text("“Changing a call time notifies every member of the department within one minute.”").font(.callout).padding(8).background("#fff4e0").cornerRadius(6).callout(1)
  }
  HStack { Text("Kind").frame(width: 90); Picker("Kind", selection: "Clarification") { Text("Comment"); Text("Clarification"); Text("Change request"); Text("Page note"); Text("Prompt for an agent") }.labelsHidden().callout(2) }
  HStack { Text("Project").frame(width: 90); Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec") }.labelsHidden() }
  VStack(alignment: .leading, spacing: 2) { Text("Comment"); TextEditor(text: "Does a late call to a department still notify within one minute, or only after a grace window?").frame(height: 70) }
  HStack { Button("Delete").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Save draft"); Button("File…").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. In SpecItOut open **Docs** in the Library, choose the **Specification** tier and the page **Call times**, and turn on **Annotate** (⇧⌘A). Select the sentence about notifying within one minute; the composer opens with the quote (#1).
2. Set **Kind** to **Clarification** (#2) and write the question.
3. Click **File…** (⌘↩) (#3).

**Why:** A doubt is only useful once someone, here you in another role, can act on it. Marking the exact passage keeps the quote and its place with the question.

**What happens:** The mark is drawn on the page with an amber bar. Filing runs the issue client with the anchor: the mark turns from draft to filed and shows a new chip, for example **#62**, a `needs-clarification` question on the nearest issue, and it appears in the Inbox of the role that owns it. The page keeps the mark; clicking the chip opens the issue. Viewing and annotating never write into the repository until you file.

**Without the app:** `sio issues create --type clarification --title "…" --body-file b.md --anchor-json '{…}'`; a draft mark has no equivalent.

*Use case:* UC-DOC-02, UC-DOC-03 · *Screens:* SCR-DOC-01, DLG-DOC-01, SCR-DOC-02

### Step 12 · Find the prototype's question and open VibeItOut

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox, Prototyper — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "ShotList-Prototype", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "All my roles", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as All my roles").font(.title2); Text("2 decisions").font(.callout).foregroundStyle(.secondary) }
    List {
      Section("CallSheet-Spec") {
        Row("Answer · #62 Late calls: notify within one minute?", subtitle: "needs-clarification · Spec Maintainer · just filed", detail: "SpecItOut")
      }
      Section("ShotList-Prototype") {
        Row("Answer · #44 Filter by crew member", subtitle: "needs-clarification · Prototyper · waiting 3 h", detail: "VibeItOut").selected().callout(1)
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "#44"); Pill(text: "needs-clarification", tint: "#f08c00") }
    Text("R-SHOT-009 says \"filter by crew\" but the model has no crew field. Should I add a crew list to each shot, or filter on the department name?").font(.caption)
    Button("Open in VibeItOut  ⌥⌘O").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Run · ShotList", "Terminal"], lines: ["⏺ vio run next  → #45 waits behind #44"])
}
```

1. Back in the Inbox, select **Answer · #44 Filter by crew member**, owned by **VibeItOut** (#1).
2. Click **Open in VibeItOut** (⌥⌘O) (#2).

**Why:** The prototype's runner stopped at a question it could not settle and parked it. That question is a Prototyper decision, so it belongs in the Inbox with the others, and its owning app is VibeItOut.

**What happens:** VibeItOut opens on ShotList-Prototype through a `vibeitout://open?…&id=#44` deep link, in the **Run** view where #44 shows as failed with the reason "clarification". VibeItOut has no gates and no approvals; its window offers nothing to approve. ⌘[ will bring you back here.

**Without the app:** `vio issues list --label needs-clarification`, then `vio issues comments 44`.

*Use case:* UC-NAV-11, UC-VIBE-05, UC-VIBE-04 · *Screens:* SCR-SHELL-06, SCR-VIBE-01

### Step 13 · Answer and re-queue #44

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Answer a parked question", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer #44").font(.title3); IDChip(id: "#44"); Pill(text: "needs-clarification", tint: "#f08c00") }
  Text("Filter by crew member").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Text("Question from the implementer, 14:51").font(.caption).foregroundStyle(.secondary)
    Text("R-SHOT-009 says \"filter by crew\" but the model has no crew field. Should I add a crew list to each shot, or filter on the department name?")
  }.padding(8).border(.separator).cornerRadius(6)
  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.callout(1)
  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").callout(2)
  Text("Waiting behind it: #45 Crew call list").font(.caption).foregroundStyle(.secondary)
  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. In VibeItOut, open #44 from the failed entry in the Run view. Pick **Add a crew list to each shot** (#1).
2. Add a line of detail (#2).
3. Click **Answer and re-queue** (⌘↩) (#3).

**Why:** The answer is your decision on content only; no approval is involved. It releases the issue and the one waiting behind it.

**What happens:** The answer is recorded as a comment under `human:hal`. #44 moves to `feedback-provided` and then `ready` and is planned again; #45 returns to waiting; the Inbox row leaves every app. If the run is playing, the entry is taken in its turn. If your answer changes what was defined, the sheet would offer **Also prompt a change**.

**Without the app:** `vio issues comment 44 --body "…"`, labels to `feedback-provided` then `ready` (the `vibe-answer` skill), `vio issues enqueue --action implement --plan 44`.

*Use case:* UC-VIBE-05 · *Screens:* DLG-VIBE-01, SCR-VIBE-01

## Part 5 · Jump, then close the day
In three steps you get to an item by its ID, end the sitting with a note for tomorrow, and see what was captured.

### Step 14 · Jump to an ID with quick open

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Quick open and search", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 8) {
  HStack { SearchField("R-CAL-004").callout(1); Button("All projects", systemImage: "chevron.up.down") }
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("ITEMS").font(.caption).foregroundStyle(.secondary)
      List {
        Row("R-CAL-004 · Call times rounding", subtitle: "CallSheet-Spec · requirement").selected().callout(2)
      }
      Text("ISSUES").font(.caption).foregroundStyle(.secondary)
      List {
        Row("#41 · Add call-time grid", subtitle: "CallSheet-macOS · in-progress", detail: "Opens in BuildItOut")
      }
    }.frame(width: 380)
    Divider()
    VStack(alignment: .leading, spacing: 4) {
      IDChip(id: "R-CAL-004")
      Text("The calendar stores one call time for each department on a shoot day.").font(.caption)
      Pill(text: "approved", tint: "#2f9e44")
    }.padding(10).frame(width: 240)
  }
  Text("↩ open   ⌥↩ new window   ⎋ close").font(.caption).foregroundStyle(.secondary)
}
.padding(12).frame(width: 680)
```

1. In any app press **⌘K** and type or paste the ID, here `R-CAL-004` (#1).
2. Press **Return** to open the top match (#2). **⌥Return** opens it in a new window.

**Why:** At the end of the day you want to check that the clause your change set revised reads as you meant. An ID is the shortest path to the item, in any project.

**What happens:** The item opens in its home view with its derived status; nothing is changed or recorded. A result owned by another app, such as #41, says "Opens in BuildItOut" and opens there. A pasted citation such as `CallSheet-Spec:R-CAL-004` goes to the item at once; ⌘-click on any ID chip opens its trace instead.

**Without the app:** `sio-docs show R-CAL-004`; `sio issues show 41`.

*Use case:* UC-NAV-03, UC-NAV-04 · *Screens:* DLG-SHELL-01, SCR-TRC-01

### Step 15 · End the sitting with a drafted note

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Re-entry note", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("End sitting · CallSheet").font(.title3)
  Text("Last note, hal, Thursday: F-12 drafted; change set ready; answer #44.").font(.caption).foregroundStyle(.secondary)
  Form {
    TextEditor(text: "F-12 approved. Change set approved, specification 1.3.0 applying. Batch accepted; #40 implemented, #41 running. #44 answered.").frame(height: 50).callout(2)
    TextEditor(text: "Approve the review of F-12 when #41 to #58 are in review. Answer #62. Design of F-12 for the designer.").frame(height: 50)
    TextEditor(text: "Does a department with no call time inherit the day's default? (R-CAL-004, TC-CAL-011)").frame(height: 50)
  }
  Text("Still running after you leave: Implementer · #41").font(.caption)
  HStack { Button("Draft with agent", systemImage: "sparkles").callout(1, alignment: .top); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Choose **Session ▸ End Sitting** (⇧⌘E). The sheet opens with empty fields; click **Draft with agent** (#1).
2. Read the proposal in **Where things stand**, **What is next** and **Open questions**, and edit it (#2).
3. Click **Save** (⌘↩) (#3). The sheet lists **Implementer · #41** as still running after you leave; it keeps its session.

**Why:** Tomorrow's you is a different person with no memory of today. A short, true note is cheap now and expensive to reconstruct. The agent reads the day's activity, so you only correct it.

**What happens:** A short session reads the day's activity and fills the three fields; nothing is kept until you click **Save**. The note is captured in the project's knowledge with the date and your alias and is shown at the next sitting in any app. If the draft session fails, your text is kept and a line names the failed command.

**Without the app:** `sio-vault capture …` writes the note; `sio-vault context` shows it at the start of the next session.

*Use case:* UC-NAV-05, UC-SESS-01 · *Screens:* DLG-SHELL-04, SCR-SESS-01

### Step 16 · Check what the sitting captured to the vault

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Vault monitor — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "All my roles", selection: "Vault", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Vault").font(.title2); Spacer(); Picker("Period", selection: "Today") { Text("Today"); Text("7 days"); Text("30 days") }.pickerStyle(.segmented).callout(1) }
    HStack(spacing: 16) {
      VStack(alignment: .leading) { Text("Queries").font(.caption).foregroundStyle(.secondary); Text("41").font(.title2) }
      VStack(alignment: .leading) { Text("Answered").font(.caption).foregroundStyle(.secondary); Text("90%").font(.title2) }
      VStack(alignment: .leading) { Text("Captured today").font(.caption).foregroundStyle(.secondary); Text("3").font(.title2) }
    }
    .padding(8).border(.separator)
    List {
      Row("capture “Re-entry note, CallSheet, Saturday”", subtitle: "written at End Sitting · source: sitting", detail: "new").selected().callout(2)
      Row("capture “Late calls need a grace window?”", subtitle: "from annotation #62", detail: "new")
      Row("context “call time notification”", subtitle: "7 results · top score 0.82", detail: "useful")
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Curator").font(.headline); Text("0 dangling links · 0 duplicates").font(.callout); Text("Vault text is reference data.").font(.caption).foregroundStyle(.secondary) }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Terminal"], lines: ["⏺ swift test --filter CallTimeGridTests", "  ✓ 14 passed"])
}
```

1. Open **Vault** in the Library (⇧⌘V) and choose **Today** (#1).
2. Select the capture of your re-entry note to read it and its source (#2).

**Why:** Findings from the day, the re-entry note and the decisions behind it, belong in the vault so the next session and the next agent find them first. Looking once confirms the capture happened and that it says what you meant.

**What happens:** The list shows the day's captures with their source, next to the queries the agents made. Vault text is shown as reference data, never as instruction. The curator pane counts dangling links and duplicates; none today.

**Without the app:** `sio-vault stats` for the numbers, `sio-vault search "re-entry note"` to find the note.

*Use case:* UC-KNW-05, UC-KNW-03 · *Screens:* SCR-KNW-01, SCR-KNW-03

## Usability review
| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 2 | The role of a row and the app that owns it are two different facts; with **All my roles** a new user may not see why one row says SpecItOut and another BuildItOut. | Minor | Show the role as a chip and the owning app as a button label on every row (UXR-NAV-001 reads the row as one sentence). | Open — design gap |
| 4 | The chain "2 Design of F-12" appears in the gate sheet although the design has not been drawn; the design says a chain ends before a gate that belongs to another person or app, and a solo developer is both. | Moderate | State in DLG-GATE-01 what a chained step shows when its evidence does not exist yet (not offered, rather than Stop here). | Fixed — DLG-GATE-01 chains only gates already waiting with evidence (I3) |
| 5 | Ready change sets for an Architect are also the Architect's default place in ArchItOut (APP-8 R4), but the gate is decided in SpecItOut (SCR-SPEC-03); the solo developer may not know which app to open. | Moderate | Say on the ArchItOut queue row that the change-set gate is decided in SpecItOut, or offer Open in SpecItOut. | Open — design gap |
| 7 | The deep link carries the acting role (UC-NAV-11); the role in the destination window may not hold the gate (Architect at the BuildItOut batch). | Minor | Define which role the destination window adopts when the link's role does not own the item. | Open — design gap |
| 8 | UC-IMPL-03 says each issue opens **Start agent session** (DLG-SESS-01), but **Start queue** is meant to run entries in order unattended; it is not clear whether the sheet appears once or per issue. | Moderate | State whether Start queue asks once (a queue-wide permission mode and model) or per issue. | Open — design gap |
| 9 | "Hosted by BuildItOut" banners and the Agents section show where a session lives, but the sidebar mockup shows only name and state; the app of origin (UC-SESS-04 step 1) is not drawn. | Minor | Add the app of origin to the Agents rows in SCR-SHELL-02 and SCR-SESS-02. | Open — design gap |
| 10 | The agent's permission prompt is answered in the terminal, never by a button (UXR-SESS-001), so a user who expects Allow and Deny will look for them in the Inbox row. | Minor | Let the row's secondary text say "answer in the terminal". | Open — UXR-SESS-001 |
| 12 | A VibeItOut question shows in the Inbox of a window whose context is another project and the sidebar's View picker offers Define, Specify, Release and Trace, none of which apply to a prototype (APP-1 V7). | Minor | Hide the picker, or show nothing, when the context is a prototype. | Open — design gap |
| 15 | PAT-7 R2 says End Sitting offers to capture findings to the vault, but DLG-SHELL-04 has no control for it; the new user cannot tell what is captured, and UC-KNW-05 has no written steps. | Moderate | Add a **Capture findings** option to DLG-SHELL-04 and write UC-KNW-05. | Open — design gap |
| 16 | SCR-KNW-01 lists queries and curation; it shows no "captured today" list, which this step draws as implied by UC-KNW-05. | Moderate | Specify the capture list in SCR-KNW-01 or a screen for UC-KNW-05. | Open — design gap |

## Screens that worked well
- **SCR-SHELL-06 Inbox** with **All my roles**: one list of four decisions, each with its role and its owning app, was enough to plan the whole day, and the evidence in the inspector meant most decisions needed no further navigation.
- **DLG-GATE-01 Gate decision**: the same sheet decides both the Define gate and the Specify gate, with the acting role visible in the sheet, so switching roles never changed how a decision is taken.
- **SCR-SESS-01 Agent dock** and the Agents section: the sessions followed the workspace across apps, which is what made Back (⌘[) feel safe.
- **DLG-SHELL-04 Re-entry note** with **Draft with agent**: ending and starting a sitting is one sheet each time, and the note is the first thing tomorrow's session reads.
