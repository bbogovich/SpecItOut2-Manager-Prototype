---
title: "UX designer: design a feature and get it approved"
---
# Tutorial: UX designer — design a feature and get it approved

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-UX · **Journey:** JR-UX · **Apps:** MockItOut, SpecItOut (a glimpse)

## What you will do

You are Fay (alias `fay`), the UX designer of CallSheet, a product that plans a film crew's call times. The Product Owner has defined feature **F-12 Call times per department**, and the hand-off from the Definition stage has filed a design issue for it. You design the department call-time screen in MockItOut, in mockitdown, with an agent to help; you submit the design as a change, and the Product Owner approves it in SpecItOut. Weeks later a change request puts the screen in doubt and you revise it.

By the end, you will have:

- opened the design issue for F-12 from MockItOut's Inbox and read its criteria and neighbouring designs;
- had the `ux-designer` agent draft screen **SCR-CALL-02 Department list**, and edited it in the Canvas and Source views, every edit being a draft;
- read the UX reviewer's report, revised the screen and compared it with the current design;
- submitted the revision as a design change and watched the Product Owner approve it after the architect's verdict;
- answered a suspect mark on the screen with a new revision.

You do all of it in 12 steps.

## You need

| Item | Detail |
|---|---|
| Apps | MockItOut (you), SpecItOut (the Product Owner's decision, shown for one step). Each project enables the plugin its kind needs: CallSheet, a SpecItOut project, enables `specitout`. |
| Projects | **CallSheet** with its Definition (0.4.0) and Design (0.3.1) tiers; feature F-12 is defined, and design issue #57 is at `ready`. |
| Role | UX Designer. The toolbar shows **Acting as UX Designer**; the Inbox lists only what waits on that role. |
| Time | About 40 minutes of your time, spread over two sittings (the approval, and the later revision, happen days apart). |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Find the work

In two steps you see the design issue the hand-off filed and open the feature it belongs to.

### Step 1 · Open the design issue in your Inbox

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — MockItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Features", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as UX Designer").font(.title2); Text("2 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }
    List {
      Section("CallSheet design") {
        Row("Design · F-12 Call times per department", subtitle: "design issue #57 · ready · waiting 1 h", detail: "MockItOut").selected().callout(1)
        Row("Confirm · SCR-CALL-01 Call time editor", subtitle: "suspect · cites F-14.AC1", detail: "MockItOut")
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "#57"); IDChip(id: "F-12"); Pill(text: "ready", tint: "#f08c00") }
    Text("Filed by the hand-off when F-12 was approved. The criteria and the designs the feature already has are in the Features view.").font(.caption)
    Button("Open in Features  ⌘↩", systemImage: "square.on.square").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["No agents running"])
}
```

1. Open MockItOut. The **Inbox** is the home view; select the row **Design · F-12 Call times per department** (#1).
2. Click **Open in Features** (#2), or press ⌘↩.

**Why:** The hand-off filed the design issue when the Product Owner approved F-12. The Inbox is where every decision or task waiting on your role appears, so you never go looking.

**What happens:** MockItOut opens the **Features** view (⌘1) on F-12 with issue #57 selected. The row stays in the Inbox until the design is applied.

**Without the app:** `sio issues list --label ready` in CallSheet's design repository shows #57; the work itself is a skill in an agent session.

*Use case:* UC-DES-01, UC-NAV-02 · *Screens:* SCR-SHELL-06, SCR-DES-01

### Step 2 · Read the feature's criteria and designs

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature design workspace", device: .desktop, chrome: "macos")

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
    .frame(width: 260)
    VStack(alignment: .leading, spacing: 8) {
      HStack { Text("F-12 Call times per department").font(.title3); Spacer(); Button("New design…", systemImage: "plus") }
      Text("Acceptance criteria").font(.caption).foregroundStyle(.secondary)
      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).callout(1)
      Text("Designs").font(.headline)
      List {
        Row("SCR-CALL-01 Call time editor", subtitle: "approved · 0.3.1").callout(2)
        Row("SCR-CALL-02 Department list", subtitle: "no design yet")
      }
      Text("Pending design issues").font(.headline)
      Row("#57 Show affected crew when a call time changes", subtitle: "ready · ux-designer agent").selected().callout(3)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#57").font(.headline)
    Pill(text: "ready", tint: "#f08c00")
    Text("Show affected crew when a call time changes (F-12.AC2)").font(.caption)
    Button("Start agent…  ⇧⌘R", systemImage: "sparkles").buttonStyle(.borderedProminent).callout(4, alignment: .top)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["No agents running"])
}
```

1. Read the **Acceptance criteria** (#1): AC1 sets a call time per department; AC2 says changing one shows who is affected.
2. Look at the **Designs** list (#2): **SCR-CALL-01 Call time editor** is approved at 0.3.1, so your new screen must sit beside it.
3. Select the pending issue **#57** (#3). It is the work you were handed.
4. Click **Start agent…** (#4) in the inspector.

**Why:** You design one feature at a time with its criteria, its existing designs and its pending issues together, so the new screen answers a criterion rather than a guess.

**What happens:** The inspector shows #57 as `ready` and the **Start agent session** sheet opens (⇧⌘R) with the item #57 already chosen.

**Without the app:** `vio-docs show F-12` for the criteria and `sio issues show 57` for the issue.

*Use case:* UC-DES-01 · *Screens:* SCR-DES-01, DLG-SESS-01

## Part 2 · Draft the screen with an agent

In three steps you ask the `ux-designer` agent for a first canvas, then edit it yourself; everything you do stays a draft.

### Step 3 · Ask the agent for a first canvas

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Start agent session", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Start agent session").font(.title3).bold()
  HStack { Text("Item").frame(width: 110); IDChip(id: "#57"); Text("Show affected crew when a call time changes").font(.callout) }
  HStack { Text("Skill or agent").frame(width: 110); Picker("Skill", selection: "ux-designer") { Text("ux-designer"); Text("ux-reviewer") }.labelsHidden().callout(1); Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }
  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-Design").font(.callout).monospaced() }
  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") }.labelsHidden() }
  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") }.labelsHidden() }
  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }
  Button("Review prompt…", systemImage: "doc.text").callout(2, alignment: .top)
  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Check that the skill is **ux-designer** (#1); the sheet chose it from the item's stage.
2. Click **Review prompt…** (#2) and read the prompt the agent will get: the issue, F-12's criteria and a request for a department call-time screen in mockitdown, using the design's shared components.
3. Click **Start** (#3), or press ⌘↩.

**Why:** You decide what the agent is asked and how far it may go. The sheet also proves the folder is trusted and the right plugin is on, so the session cannot start in the wrong place.

**What happens:** The sheet closes and the **agent dock** opens on a new tab **ux-designer · #57** with a green dot: the agent is working. The dock belongs to the workspace, so the tab is visible in every app.

**Without the app:** In the design repository: `claude`, then "Use the ux-designer skill on #57" in the agent session.

*Use case:* UC-DES-03, UC-SESS-01 · *Screens:* DLG-SESS-01, SCR-SESS-01

### Step 4 · See the first canvas

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Canvas — SCR-CALL-02", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Canvas", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("SCR-CALL-02 Department list").font(.title3); Pill(text: "draft", tint: "#f08c00"); Spacer(); Text("Canvas · Prompt · Source").font(.caption).foregroundStyle(.secondary) }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("Call times").font(.headline)
        List {
          Row("Camera", subtitle: "06:30")
          Row("Grip", subtitle: "07:00")
          Row("Sound", subtitle: "07:00")
        }
        HStack { Button("Add department", systemImage: "plus"); Button("Save call times").buttonStyle(.borderedProminent) }
      }
      .padding(10).border(.separator).cornerRadius(6).callout(1)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("SCR-CALL-02").font(.headline)
    Pill(text: "draft by ux-designer agent", tint: "#f08c00")
    Text("Draft of #57 · stored design unchanged").font(.caption)
    Button("Open on the canvas").buttonStyle(.borderedProminent)
    Button("Compare with current")
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57", "Terminal"], lines: ["⏺ drafted SCR-CALL-02 from #57", "⏺ mockitdown check → 0 errors", "  Draft ready. Open it on the canvas."]).callout(2)
}
```

1. Look at the **Canvas** (#1): the agent drew the department list with a call time per department.
2. Read the agent's last lines in the **dock** (#2): it ran `mockitdown check` and reports no errors.

**Why:** The agent works in the open: you see what it drew and what it checked before you change anything. It has not touched the approved design; it wrote a draft.

**What happens:** MockItOut switches to the **Canvas** view with the mockup rendered. The item carries a **draft** pill, and the same pill shows in SpecItOut and the other apps within five seconds.

**Without the app:** `sio change start 57 SCR-CALL-02` makes the draft; the agent edits `SCR-CALL-02/.draft/mockup.mockitdown` and runs `mockitdown check`.

*Use case:* UC-DES-03 · *Screens:* SCR-DES-01, SCR-SESS-01

### Step 5 · Edit on the canvas and in the source

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Canvas and Source — SCR-CALL-02", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Canvas", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("SCR-CALL-02 Department list").font(.title3); Pill(text: "draft", tint: "#f08c00"); Spacer(); Text("Canvas · Prompt · Source").font(.caption).foregroundStyle(.secondary) }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("Call times").font(.headline)
        List {
          Row("Camera", subtitle: "06:30")
          Row("Grip", subtitle: "07:00")
          Row("Sound", subtitle: "07:00").callout(1)
        }
        HStack { Button("Add department", systemImage: "plus"); Button("Save call times").buttonStyle(.borderedProminent) }
      }
      .padding(10).border(.separator).cornerRadius(6)
      VStack(alignment: .leading, spacing: 4) {
        Text("Source").font(.caption).foregroundStyle(.secondary).callout(2)
        CodeBlock(code: "Text(\"Call times\").font(.headline)\nList {\n  Row(\"Camera\", subtitle: \"06:30\")\n  Row(\"Sound\", subtitle: \"07:00\")\n}")
      }.frame(width: 360)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("SCR-CALL-02").font(.headline)
    Pill(text: "draft by you", tint: "#f08c00")
    Text("2 edits since the agent's draft").font(.caption)
    Text("mockitdown check: 0 errors").font(.caption).callout(3)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57", "Terminal"], lines: ["⏺ drafted SCR-CALL-02 from #57", "  idle"])
}
```

1. On the canvas, double-click the **Sound** row (#1) and rename its time to 07:15.
2. Switch to **Source** (#2): the same file as text. Add a line that labels the list "Call times by department" and press ⌘S.
3. Read the check result in the inspector (#3): **mockitdown check: 0 errors**.

**Why:** Canvas, Prompt and Source are three views of one file, so you use whichever is quickest for the change. Every edit is held as a draft, never written over the approved design.

**What happens:** The inspector now says **draft by you**. Nothing in the stored design has moved; the draft shows in every app's design list.

**Without the app:** Edit `SCR-CALL-02/.draft/mockup.mockitdown`, then `mockitdown check`.

*Use case:* UC-DES-03 · *Screens:* SCR-DES-01

## Part 3 · Review, revise and submit

In four steps you read the reviewer's report, revise, compare with the current design and submit the change.

### Step 6 · Read the UX reviewer's report

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Design detail — SCR-CALL-02", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Canvas", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("SCR-CALL-02 Department list").font(.title3); Pill(text: "draft by you", tint: "#f08c00"); Spacer(); Text("UX reviewer report").font(.caption) }
    Text("Findings").font(.headline)
    List {
      Row("1 · AC2 not met", subtitle: "Changing a call time does not show who is affected. Add the affected crew.", detail: "must fix").selected().callout(1)
      Row("2 · Time format", subtitle: "Times show 24 hour without a hint; add the format to the field.", detail: "should fix")
      Row("3 · Empty state", subtitle: "No departments yet: the list shows nothing.", detail: "advice")
    }
    Text("Checks passed: components from the shared kit · labels match the glossary · mockitdown check").font(.caption).foregroundStyle(.secondary)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Report").font(.headline)
    Text("Written by agent ux-reviewer on #57 · bound to your draft").font(.caption)
    Button("Ask the ux-designer agent to fix finding 1", systemImage: "sparkles").buttonStyle(.borderedProminent).callout(2, alignment: .top)
    Button("Mark finding resolved")
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57", "ux-reviewer · #57", "Terminal"], lines: ["⏺ ux-reviewer: 3 findings on SCR-CALL-02", "  report saved on #57"])
}
```

1. Read finding **1 · AC2 not met** (#1): the screen does not show who is affected by a change.
2. Click **Ask the ux-designer agent to fix finding 1** (#2).

**Why:** A reviewer agent checks the draft against the criteria and the design rules before a person is asked to approve it. It advises; it cannot approve anything.

**What happens:** The dock opens the Prompt view of the `ux-designer · #57` tab with finding 1 already cited. The other two findings stay open for you.

**Without the app:** Run the reviewer skill (`ux-reviewer`) on #57 in the design repository's agent session; the report is posted on the issue.

*Use case:* UC-DES-10, UC-DES-06 · *Screens:* SCR-DES-03, SCR-SESS-01

### Step 7 · Revise with the agent

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt — SCR-CALL-02", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Canvas", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("SCR-CALL-02 Department list").font(.title3); Pill(text: "revision 2", tint: "#7048e8"); Spacer(); Text("Prompt").font(.caption) }
    Text("You").font(.caption).foregroundStyle(.secondary)
    Text("Fix finding 1 (AC2): show the affected crew count when a call time changes. Keep my 07:15 edit.").font(.callout).padding(8).border(.separator).cornerRadius(6).callout(1)
    Text("ux-designer").font(.caption).foregroundStyle(.secondary)
    Text("Added the element Affected crew: 6 under the list, and the rule that it updates as soon as a time changes. Kept your 07:15 edit and the new list label. mockitdown check: 0 errors.").font(.callout).padding(8).background("#d3f9d8").cornerRadius(6)
    HStack { Text("Also fix finding 2 and 3?").font(.callout); Button("Yes, fix both"); Button("Not now") }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Revisions").font(.headline)
    Row("Revision 2", subtitle: "from the agent").selected()
    Row("Revision 1", subtitle: "you")
    Button("Compare with current").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57"], lines: ["⏺ posted revision 2 to #57", "  mockitdown check → 0 errors"])
}
```

1. Check that your prompt (#1) asks for finding 1 and keeps your own edit; press Return in the dock.
2. When the agent posts **revision 2**, click **Compare with current** (#2).

**Why:** Feedback goes to the agent as comments or as a full revision; each revision is numbered, so you can always go back to the one before.

**What happens:** The agent adds **Affected crew: 6** and posts **revision 2** to #57. The draft is still a draft; the approved design is unchanged.

**Without the app:** Comment on #57 with the feedback; `sio change record 57 --kind revision --summary "Show affected crew"` records the revision.

*Use case:* UC-DES-06, UC-DES-04 · *Screens:* SCR-DES-02, SCR-SESS-01

### Step 8 · Compare your revision with the current design

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Revision compare", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Compare", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("SCR-CALL-02 Department list").font(.title3)
      Pill(text: "revision 2", tint: "#7048e8")
      Spacer()
      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).callout(1)
    }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Current 0.3.1").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30"); Row("Grip · 07:00"); Row("Sound · 07:00") }
      }
      VStack(alignment: .leading, spacing: 4) {
        Text("Proposed").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30"); Row("Grip · 07:00"); Row("Sound · 07:15").background("#fff3bf"); Row("Affected crew: 6", subtitle: "new element").background("#d3f9d8") }
      }
    }
    .callout(2)
    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changes").font(.headline)
    Text("1 added · 1 changed · 0 removed").font(.caption)
    Text("Revisions").font(.headline)
    Row("Revision 2", subtitle: "from the agent").selected()
    Row("Revision 1", subtitle: "you")
    Text("mockitdown check: 0 errors").font(.caption)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["ux-designer · #57"], lines: ["⏺ posted revision 2 to #57", "  mockitdown check → 0 errors"])
}
```

1. Pick a **Mode** (#1): try **Overlay**, then **Text difference**, then come back to **Side by side**.
2. Step through the marked elements (#2): the green **Affected crew: 6** is new, the yellow **Sound · 07:15** changed.
3. Click **Submit change** (#3).

**Why:** A change is reviewed by comparing, not by reading a whole screen again: the comparison is the first thing the Product Owner and architect see too. If the current design moved after you began, the view switches to three columns (base, current, proposed) and says so.

**What happens:** **Submit change** is enabled because the check passes. The draft is recorded as a change on #57 with its generated difference as the body. You cannot approve it; the button only submits.

**Without the app:** `mockitdown render` of both revisions, `git diff` on the draft folder, then `sio change record 57 --kind revision --summary "…"`.

*Use case:* UC-DES-05, UC-DES-04 · *Screens:* SCR-DES-02

### Step 9 · Submit the design and let the review run

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature design workspace", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Features", role: "UX Designer", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("F-12 Call times per department").font(.title3); Spacer(); Button("New design…", systemImage: "plus") }
    Text("Designs").font(.headline)
    List {
      Row("SCR-CALL-01 Call time editor", subtitle: "approved · 0.3.1")
      Row("SCR-CALL-02 Department list", subtitle: "submitted · waiting for the architect's verdict, then the Product Owner").selected().callout(1)
    }
    Text("Pending design issues").font(.headline)
    Row("#57 Show affected crew when a call time changes", subtitle: "submitted by you · ready for the architect").callout(2)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("SCR-CALL-02").font(.headline)
    Pill(text: "submitted", tint: "#7048e8")
    Text("Verdict: waiting (ArchItOut)").font(.caption)
    Text("Gate: Product Owner").font(.caption)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["⏺ change 57 recorded on SCR-CALL-02", "  The architect reviews feasibility; the Product Owner decides the design gate."])
}
```

1. Find **SCR-CALL-02** in the **Designs** list (#1): its state is **submitted**.
2. Read the pending issue (#2): it now waits on the architect.

**Why:** Your part of the gate ends here. The architect checks that the screen can be built and marks the design ready with a verdict; only then does the Product Owner's decision appear.

**What happens:** The architect gives a feasible verdict in ArchItOut and the issue is marked `ready` for approval. That puts a row **Approve design** into the Product Owner's Inbox; your own Inbox count drops to 1.

**Without the app:** `sio issues show 57` shows the labels; nothing for you to run until the verdict.

*Use case:* UC-DES-09 · *Screens:* SCR-DES-01, SCR-DES-03

## Part 4 · Approval and a later change

In three steps you glimpse the Product Owner's approval, then handle the suspect mark a later change request leaves on the screen.

### Step 10 · The Product Owner approves in SpecItOut

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("2 decisions").font(.callout).foregroundStyle(.secondary); Spacer() }
    List {
      Section("CallSheet design") {
        Row("Approve design · SCR-CALL-02 Department list", subtitle: "design issue #57 · architect: feasible · waiting 3 h", detail: "SpecItOut").selected().callout(1)
      }
      Section("CallSheet definition") {
        Row("Approve · F-12.CR-1 Rounding rule", subtitle: "change request · waiting 5 h", detail: "SpecItOut")
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "SCR-CALL-02"); IDChip(id: "#57"); Pill(text: "ready", tint: "#f08c00") }
    Text("Comparison: 1 added, 1 changed · Verdict: feasible · UX review: finding 1 resolved, 2 and 3 noted · 4 checks passed. Approving raises the design from 0.3.1 to 0.4.0.").font(.caption)
    Button("Diff against 0.3.1  ⌘D")
    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top)
    Text("Decided by a person acting as Product Owner (ana). Agents cannot approve.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Definition-author · F-14", "Terminal"], lines: ["⏺ Reading feature F-14"])
}
```

1. Switch to SpecItOut as the Product Owner, `ana`: the Inbox lists **Approve design · SCR-CALL-02 Department list** (#1), owned by SpecItOut.
2. Click **Decide…** (#2). The gate sheet opens with the comparison, the verdict, the reviewer's report and the checks; **Approve** (⌘↩) or **Request changes** (⌥⌘↩) is ana's decision.

**Why:** Approval is a decision by a person in a named role, taken in the app that owns it, with the evidence in front of her. You, and every agent, can only submit.

**What happens:** Ana approves. The row leaves every app's Inbox, issue #57 becomes `approved` with her name, and applying the change raises the design from 0.3.1 to 0.4.0. In MockItOut SCR-CALL-02 now reads **approved · 0.4.0**.

**Without the app:** `sio issues label 57 --set approved` (a person, `--actor human:ana`), then `sio change apply 57 --bump minor --summary "…"`.

*Use case:* UC-DES-09, UC-GATE-01 · *Screens:* SCR-SHELL-06, DLG-GATE-01

### Step 11 · Meet the suspect mark

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Suspect design — SCR-CALL-02", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Features", role: "UX Designer", selection: "Inbox", inbox: 1) content: {
  HStack(alignment: .top, spacing: 12) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Features").font(.headline)
      List {
        Row("F-12 Call times per department", subtitle: "2 designs · 1 suspect").selected()
        Row("F-14 Crew availability", subtitle: "1 design")
      }
    }
    .frame(width: 260)
    VStack(alignment: .leading, spacing: 8) {
      Text("F-12 Call times per department").font(.title3)
      Text("Designs").font(.headline)
      List {
        Row("SCR-CALL-01 Call time editor", subtitle: "approved · 0.3.1")
        Row("SCR-CALL-02 Department list", subtitle: "suspect · cites F-12.AC2, changed in definition 0.5.0").selected().callout(1)
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Upstream change").font(.headline)
    HStack { IDChip(id: "F-12.AC2"); Text("pinned 0.4.0, now 0.5.0").font(.caption) }
    Text("AC2 changed: the affected crew are shown with their call times, not only counted. Change request F-12.CR-2 applied.").font(.callout)
    HStack { Button("Confirm still holds…").callout(2, alignment: .top); Button("Revise").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
    Button("Ask the ux-designer agent", systemImage: "sparkles")
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["No agents running"])
}
```

1. Open the **Features** view: **SCR-CALL-02** carries a suspect mark (#1) naming the item it cites and what changed.
2. Read the inspector. If the change cannot affect the screen, **Confirm still holds…** (#2) asks for one sentence and repins it.
3. Here AC2 now asks for call times, not just a count, so click **Revise** (#3).

**Why:** When a change request is applied, every design that cites the changed criterion is put in doubt. You settle each one, by confirming with a reason or by revising, so no suspect is left silently.

**What happens:** **Revise** opens a new draft of SCR-CALL-02 from the approved 0.4.0 with the **Compare** view beside it, and a design issue for the change. The suspect mark stays until the change is applied or you confirm.

**Without the app:** `vio-docs suspects --tier design` lists it; `vio-docs repin SCR-CALL-02 --tier design` confirms; `vio-docs draft SCR-CALL-02` revises.

*Use case:* UC-DES-07, UC-TRC-04 · *Screens:* SCR-DES-01, SCR-TRC-02, DLG-TRC-01

### Step 12 · Revise the suspect screen and submit again

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Revision compare", device: .desktop, chrome: "macos")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Compare", role: "UX Designer", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("SCR-CALL-02 Department list").font(.title3)
      Pill(text: "revision 1 of the change", tint: "#7048e8")
      Spacer()
      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented)
    }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Current 0.4.0").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30"); Row("Sound · 07:15"); Row("Affected crew: 6") }
      }
      VStack(alignment: .leading, spacing: 4) {
        Text("Proposed").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30"); Row("Sound · 07:15"); Row("Affected crew: 6 · Ben 06:00, Chris 06:30 …", subtitle: "changed").background("#fff3bf").callout(1) }
      }
    }
    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changes").font(.headline)
    Text("0 added · 1 changed · 0 removed").font(.caption)
    Pill(text: "suspect: clears when applied", tint: "#e8590c")
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["ux-designer · F-12.CR-2"], lines: ["⏺ drafted revision from F-12.CR-2", "  mockitdown check → 0 errors"])
}
```

1. Check the one marked change (#1): the affected crew now appear with their call times.
2. Click **Submit change** (#2). The same route follows: architect's verdict, then the Product Owner's approval.

**Why:** The revision goes through the same gate as the first design, so the suspect is settled by an approved change, not by editing the approved screen.

**What happens:** The change is recorded on the new issue and waits for the verdict. When it is applied, the design moves to 0.5.0 and the suspect mark leaves SCR-CALL-02.

**Without the app:** `vio-docs draft SCR-CALL-02`, edit, `sio change record <n> --kind revision --summary "…"`.

*Use case:* UC-DES-07, UC-DES-05 · *Screens:* SCR-DES-02, SCR-DES-01

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | MockItOut's Inbox has no screen of its own; the design shows only SpecItOut's (SCR-SHELL-06). It is not stated which button opens a design issue in Features, nor what the owning-app row offers (Decide… is for gates). | Moderate | Define the MockItOut inbox row action for a ready design issue (Open in Features) in SCR-SHELL-06 or SCR-DES-01. | Open, design gap |
| 3 | The skill choices in DLG-SESS-01 are implementer, review, diagnose; `ux-designer` and `ux-reviewer` are used by the design but not listed. | Minor | Add the design-stage skills to the sheet. | Open, design gap |
| 4, 5 | The Canvas, Prompt and Source views are named by UC-DES-03 but have no screen; only the Features and Compare views are drawn, so what you edit, how a canvas edit selects an element and where Save lives are undefined. | Major | Draw the Canvas view with Prompt and Source as tabs of one screen (a new SCR-DES item). | Open, design gap |
| 6, 9 | SCR-DES-03 (design detail with the reviewer's report and verdict) is a stub, and UC-DES-10, UC-DES-13 and the Prompt reply to a finding have no clauses. The sequence submitted → verdict → ready is not drawn anywhere in MockItOut. | Major | Complete SCR-DES-03 with findings, resolve and the verdict strip; add a state line to the Designs list. | Open, design gap |
| 8 | Submit change has no confirmation, and nothing says it posts to the issue the first time. Disabled state is described but the reason is not worded. | Minor | Say "Fix 1 error first" beside the disabled button. | Open |
| 10 | The Product Owner's row and evidence follow SCR-SHELL-06, but the design gate's consequence text (version bump) is only in UC-DES-09. | Minor | Add a Design gate variant to DLG-GATE-01's consequences. | Open |
| 11 | The journey (JR-UX) cites UC-DES-05, UC-DES-07 and UC-DES-11 for the report and the suspect; the use cases say the report is UC-DES-10, the suspect UC-DES-07, and UC-DES-11 is about refining draft use cases. | Minor | Correct the journey's citations. | Open, design gap |
| 11 | A suspect mark appears in the Inbox, the Features list and SpecItOut's Trace (SCR-TRC-02), where the owner is shown as UX Designer; "Revise" there must hand off to MockItOut and the design does not say how the draft is started. | Moderate | State that Revise starts the draft and opens it in MockItOut (APP-7). | Open |
| 1-12 | Many UC-DES clauses (preconditions, alternatives, gate) are still "to write", so the steps follow the Main success scenarios and the screens only. | Minor | Finish the design use cases. | Open |

## Screens that worked well

- **SCR-DES-01 Feature design workspace:** criteria, existing designs and the pending issue on one page told you what to build and what it had to sit beside, with the draft's owner and state visible.
- **SCR-DES-02 Revision compare:** side by side, overlay and text on one screen, with new elements marked and the base-moved notice, made the review and the submit a single place.
- **DLG-SESS-01 Start agent session and the dock:** the trust and plugin checks and the visible agent tab meant you could see the agent work and trust it did not touch the approved design.
- **DLG-GATE-01 Gate decision:** the Product Owner sees the comparison, verdict and report in one sheet, and the sheet itself makes clear that approval is a person's decision.
