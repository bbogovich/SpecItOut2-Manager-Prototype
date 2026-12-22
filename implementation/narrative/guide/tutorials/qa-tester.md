---
title: "QA tester: verify a work item and file a bug"
---
# Tutorial: QA tester — verify a work item and file a bug

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-QA · **Journey:** JR-QA · **Apps:** BuildItOut (with the trace and documentation viewer of the shared kit)

## What you will do

You are `dee`, the QA tester on **CallSheet**, a call-sheet app for film crews. The developers have built work item **F-12** (call times per department) in **CallSheet-macOS**, and its verification items are ready to run. You will run them against the build, record what you saw with evidence, and send back what does not work.

By the end, you will have:

- found the verification items that are ready for F-12 and read the requirement behind one of them;
- passed one item with your observation and evidence;
- failed another item (a call time shown in the wrong time zone) and filed a bug that carries its trace: F-12.AC4, R-CAL-004 and TC-CAL-004.2;
- seen the bug arrive at triage for the developer;
- re-run the failed item on the fixed build, with new evidence, and passed it.

You do this in 12 steps.

## You need

| Item | Detail |
|---|---|
| Apps | BuildItOut (the SpecItOut project CallSheet-macOS enables the `specitout` plugin). The trace and the documentation viewer are part of every app's window. |
| Projects | **CallSheet** with its tiers (Specification 1.2.0) and the code project **CallSheet-macOS**, in your workspace. A build of F-12 (0.9.2) can be run. |
| Role | QA Tester. The toolbar shows **Acting as QA Tester**; your decisions are recorded as `human:dee`. |
| Time | About 20 minutes, plus the wait for the developer's fix. |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Find what to verify

In three steps you open Verify, pick the items for F-12 and read the requirement behind one.

### Step 1 · Open Verify as QA Tester

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Verify", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { Text("Test items").font(.title3).callout(1); Spacer(); Button("File bug") }
    Text("Choose a work item to see its verification items.").font(.callout).foregroundStyle(.secondary)
    List {
      Section("Ready to verify") {
        Row("F-12 Call times per department", subtitle: "3 items · build 0.9.2 · 0 passed").callout(2)
        Row("F-14 Crew roster export", subtitle: "2 items · build 0.9.2 · 2 passed")
      }
    }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Open BuildItOut and the workspace that holds CallSheet; the project **CallSheet-macOS** is selected in the sidebar.
2. Check the toolbar says **Acting as QA Tester** and the view picker shows **Verify**; if not, press ⌘4 (#1).
3. Find **F-12 Call times per department** in the list (#2).

**Why:** Verify is the QA tester's home view; the role you act in sets what the window offers and what it records.

**What happens:** The view lists the work items that have verification items and a runnable build, with the count of passed items for each.

**Without the app:** `sio items status --work-item F-12`

*Use case:* UC-NAV-01, UC-TEST-01 · *Screens:* SCR-TEST-01

### Step 2 · Pick the items of F-12

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Test items of F-12", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { IDChip(id: "F-12"); Text("Call times per department").font(.title3); Text("Build 0.9.2 · commit 7c1e90a").font(.caption).foregroundStyle(.secondary); Spacer(); Text("0 of 3 passed").font(.caption) }
    List {
      Section("Verification items") {
        Row("V-6 Roster order survives export", subtitle: "F-12.AC2 · R-CAL-002 · open · no result yet")
        Row("V-7 Call time shown per department", subtitle: "F-12.AC4 · R-CAL-004 · open · no result yet").selected()
        Row("V-8 Call time notification", subtitle: "F-12.AC5 · R-CAL-004 · open · no result yet")
      }
    }.callout(1)
    HStack { IDChip(id: "V-7"); IDChip(id: "F-12.AC4"); IDChip(id: "R-CAL-004").callout(2); IDChip(id: "TC-CAL-004.2"); Spacer(); Button("Run item").buttonStyle(.borderedProminent) }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Click **F-12 Call times per department** in the list; its items open (#1).
2. Look at each row: the requirement it checks, its state and its last result. No item has a result yet.
3. Notice the chips on **V-7**: the acceptance criterion, the requirement **R-CAL-004** and the test case (#2).

**Why:** You see at a glance what is ready to run and what each item is supposed to prove.

**What happens:** The list shows three items with requirement, state and last result; the header shows the build under test and **0 of 3 passed**.

**Without the app:** `sio items status --work-item F-12`

*Use case:* UC-TEST-01 · *Screens:* SCR-TEST-01

### Step 3 · Read the requirement in the documentation viewer

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Documentation viewer", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "Docs", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 0) {
    HStack(spacing: 8) {
      Picker("Tier", selection: "Specification") { Text("Definition"); Text("Design"); Text("Specification"); Text("Implementation") }.pickerStyle(.segmented)
      Picker("Version", selection: "Current") { Text("Current"); Text("1.2.0"); Text("1.1.0") }
      Spacer()
      Toggle("Changes since 1.1.0", isOn: false)
    }.padding(8)
    Divider()
    HStack(alignment: .top, spacing: 0) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Pages").font(.caption).foregroundStyle(.secondary)
        Label("Overview", systemImage: "doc.text")
        Label("Call times", systemImage: "doc.text")
        Label("Departments", systemImage: "doc.text")
      }.padding(8).frame(width: 150)
      VStack(alignment: .leading, spacing: 8) {
        HStack { IDChip(id: "R-CAL-004"); Text("Call times").font(.title2) }
        Text("A call time is the hour a department must be on set. It is entered per department and per shooting day.")
        Text("The call time is shown in the time zone of the shooting location, whatever the time zone of the person reading it.").padding(6).background("#e6fcf5").callout(1)
        Text("Changing a call time notifies every member of the department within one minute.")
      }.padding(12).frame(maxWidth: .infinity)
    }.frame(maxHeight: .infinity)
  }
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Click the chip **R-CAL-004** on item V-7; the requirement opens on the Specification site (#1).
2. Read the paragraph about the time zone. This is what V-7 must prove.
3. Press ⌘[ to go back to the item.

**Why:** The steps tell you what to do; the requirement tells you what is right. Reading it before you run the item stops you from judging against your own guess.

**What happens:** The viewer opens the page of the Specification at the current version, scrolled to R-CAL-004. Nothing in the repository changes; the site is built in the app's own folder.

**Without the app:** `sio-docs show R-CAL-004`

*Use case:* UC-NAV-03, UC-DOC-01 · *Screens:* SCR-DOC-01

## Part 2 · Run the items

In four steps you pass V-6 and fail V-7, and file the bug.

### Step 4 · Run V-6 step by step

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Item run V-6", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 4) {
      HStack { IDChip(id: "V-6"); Text("Roster order survives export").font(.title3); Pill(text: "open", tint: "#868e96") }
      HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-002"); IDChip(id: "TC-CAL-002.1"); Text("Build 0.9.2 · commit 7c1e90a").font(.caption).foregroundStyle(.secondary) }
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Steps").font(.headline)
      Checkbox("1  Open the sample show 'Harbor Lights'", isOn: true).callout(1)
      Checkbox("2  Export the roster to CSV", isOn: true)
      Checkbox("3  Open the file and compare the order of the departments", isOn: true)
    }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) { Text("Expected").font(.headline); Text("Departments appear in the same order as in the roster.").font(.callout) }.frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 4) { Text("Observed").font(.headline); TextField("What happened", text: "The CSV lists Camera, Grip, Sound, as in the roster.").callout(2) }.frame(maxWidth: .infinity)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Evidence").font(.headline)
      HStack { Chip("roster-export.png · 96 KB").callout(3) }
      Text("Drop files here or paste a screenshot").font(.caption).foregroundStyle(.secondary).padding(8).border(.separator).cornerRadius(6)
    }
    HStack(spacing: 8) { Button("Pass").buttonStyle(.borderedProminent); Button("Fail and file bug…"); Button("Skip"); Spacer(); Button("Run with agent", systemImage: "sparkles") }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Select **V-6** and press Return; the run view opens. Follow each numbered step in CallSheet and tick it when done (#1).
2. Type what you saw in **Observed** (#2).
3. Drop the screenshot of the exported file on **Evidence**, or paste it (#3).

**Why:** A result with no observation and no evidence cannot be trusted later. The ticks are only for you: they keep your place if you are interrupted.

**What happens:** Each tick is kept as a local draft. The attached file shows its name and size. **Pass** is enabled once Observed is not empty and one piece of evidence is attached.

**Without the app:** run the steps by hand; the evidence files are stored beside the item's documents and named in the observed text (there is no client command to attach them yet, UXQ-1).

*Use case:* UC-TEST-01 · *Screens:* SCR-TEST-02

### Step 5 · Pass V-6

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — V-6 passed", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { IDChip(id: "V-6"); Text("Roster order survives export").font(.title3); Pill(text: "open", tint: "#868e96") }
    Text("Observed: The CSV lists Camera, Grip, Sound, as in the roster.").font(.callout)
    HStack { Chip("roster-export.png · 96 KB") }
    HStack(spacing: 8) { Button("Pass").buttonStyle(.borderedProminent).callout(1, alignment: .top); Button("Fail and file bug…"); Button("Skip") }
    Divider()
    HStack { IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("1 of 3 passed").font(.caption).callout(2) }
    List {
      Row("V-6 Roster order survives export", subtitle: "Passed · build 0.9.2 · dee · 10:42")
      Row("V-7 Call time shown per department", subtitle: "open · no result yet")
      Row("V-8 Call time notification", subtitle: "open · no result yet")
    }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Click **Pass** (or press ⌘↩) (#1).
2. Look at the item list: V-6 shows **Passed**, and the header count changes (#2).

**Why:** Passing is your result alone, not a gate; it is recorded straight away with the build, your alias and the time.

**What happens:** The item shows **Passed** with build 0.9.2, `dee` and the time. The work item's count becomes **1 of 3 passed**. The history of V-6 lists this result.

**Without the app:** `sio items result V-6 --outcome pass --observed 'The CSV lists Camera, Grip, Sound, as in the roster.'`

*Use case:* UC-TEST-02 · *Screens:* SCR-TEST-02, SCR-TEST-01

### Step 6 · Run V-7 and record what is wrong

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Item run V-7", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 4) {
      HStack { IDChip(id: "V-7"); Text("Call time shown per department").font(.title3); Pill(text: "open", tint: "#868e96") }
      HStack { IDChip(id: "F-12.AC4"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("Build 0.9.2 · commit 7c1e90a").font(.caption).foregroundStyle(.secondary) }
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Steps").font(.headline)
      Checkbox("1  Open CallSheet and the sample show 'Harbor Lights' (location: Pittsburgh)", isOn: true)
      Checkbox("2  Set the Mac's time zone to Los Angeles", isOn: true)
      Checkbox("3  Open the call-time grid", isOn: true)
      Checkbox("4  Read the call time of Camera", isOn: true).callout(1)
    }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) { Text("Expected").font(.headline); Text("Camera 07:30, in the time zone of the shooting location.").font(.callout) }.frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 4) { Text("Observed").font(.headline); TextField("What happened", text: "Camera shows 04:30: the call time is shown in my Mac's time zone, not the location's.").callout(2) }.frame(maxWidth: .infinity)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Evidence").font(.headline)
      HStack { Chip("camera-0430.png · 188 KB").callout(3); Chip("run-0412.log · 4 KB") }
    }
    HStack(spacing: 8) { Button("Pass"); Button("Fail and file bug…").buttonStyle(.borderedProminent); Button("Skip"); Spacer(); Button("Run with agent", systemImage: "sparkles") }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Select **V-7** and press Return. Follow the four steps and tick each (#1).
2. Type exactly what you saw in **Observed**: the time and why it is wrong (#2).
3. Attach the screenshot and the log (#3).

**Why:** A bug report is only as good as the observation behind it. The sheet in the next step is filled from what you write here.

**What happens:** The steps, the observation and the evidence are kept as a draft. **Fail and file bug…** is enabled because Observed is not empty. **Pass** stays available, but your observation says the item does not hold.

**Without the app:** run the steps by hand against the build, then keep the observation for the next command.

*Use case:* UC-TEST-01 · *Screens:* SCR-TEST-02

### Step 7 · Fail the item and file the bug

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "File bug — BuildItOut", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("File bug from item V-7").font(.headline)
  HStack(spacing: 8) {
    TextField("Title", text: "Camera call time shown in the wrong time zone").frame(maxWidth: .infinity).callout(1)
    Picker("Priority", selection: "high") { Text("critical"); Text("high"); Text("medium"); Text("low") }.callout(2)
  }
  VStack(alignment: .leading, spacing: 4) {
    Text("Report").font(.subheadline)
    Text("Steps: 1 Open 'Harbor Lights' (Pittsburgh). 2 Set the Mac to Los Angeles. 3 Open the call-time grid. 4 Read Camera.").font(.caption)
    Text("Expected: Camera 07:30.   Observed: Camera shows 04:30, in the Mac's time zone.").font(.caption)
  }.padding(8).border(.separator).cornerRadius(6)
  HStack(spacing: 6) {
    Text("Inherits").font(.caption).foregroundStyle(.secondary)
    IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "F-12.AC4"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("build 0.9.2").font(.caption)
  }.callout(3)
  VStack(alignment: .leading, spacing: 4) {
    Checkbox("camera-0430.png · 188 KB", isOn: true)
    Checkbox("run-0412.log · 4 KB", isOn: true)
  }
  HStack {
    Text("Lands at triage for the Developer").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel")
    Button("File bug").buttonStyle(.borderedProminent).callout(4, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

1. In V-7, click **Fail and file bug…**; the **File bug** sheet opens, filled in from the item and your observation. Edit the title if you like (#1).
2. Set the priority to **high** (#2).
3. Check the **Inherits** row: item, work item, acceptance criterion, requirement, test case and build. You cannot edit these, and you do not have to retype them (#3).
4. Click **File bug** (or press ⌘↩) (#4).

**Why:** The developer gets the whole trace with the bug, so nobody has to ask which requirement or which build you meant.

**What happens:** In one step the app records the failed result and files the bug at triage, linked to V-7. If the command fails, a banner says so and your draft is kept; nothing is recorded half-way. If an open bug already exists for V-7, the sheet offers **Add to #58** as a comment instead.

**Without the app:** `sio items result V-7 --outcome fail --observed 'Camera shows 04:30 …' --bug`, then `sio issues show <bug>`

*Use case:* UC-TEST-02, UC-TEST-03 · *Screens:* DLG-TEST-01, SCR-TEST-02

## Part 3 · The bug reaches the developer

In two steps you see the item show its bug, and the bug waiting at triage.

### Step 8 · See V-7 Failed with its bug

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — V-7 failed", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { IDChip(id: "V-7"); Text("Call time shown per department").font(.title3); Pill(text: "failed", tint: "#e03131"); IDChip(id: "#58").callout(1) }
    HStack { IDChip(id: "F-12.AC4"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("Build 0.9.2 · failed by dee · 10:58").font(.caption).foregroundStyle(.secondary) }
    Text("Observed: Camera shows 04:30: the call time is shown in my Mac's time zone, not the location's.").font(.callout)
    Text("Earlier evidence").font(.headline)
    HStack { Chip("camera-0430.png · 188 KB"); Chip("run-0412.log · 4 KB") }
    HStack(spacing: 8) { Button("Pass").disabled(true); Button("Skip") }.callout(2)
    Divider()
    HStack { IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("1 passed · 1 failed · 1 open").font(.caption) }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Look at the run view: V-7 shows **Failed** and the new bug chip **#58** (#1).
2. Notice that **Pass** is now disabled for V-7 (#2).
3. Click V-8 in the list and run it later; V-7 now waits for the fix.

**Why:** The failure and the bug stay tied together, so the readiness of F-12 reflects an open bug and not a forgotten note.

**What happens:** V-7 is **Failed** and links to bug #58. Your evidence stays listed under **Earlier evidence**. The work item header reads **1 passed · 1 failed · 1 open**.

**Without the app:** `sio items status --work-item F-12`

*Use case:* UC-TEST-03 · *Screens:* SCR-TEST-02

### Step 9 · See the bug land in the developer's triage

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Bugs", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Bugs", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Bugs").font(.headline)
      List {
        Section("triage · 1") { Row("#58 Camera call time shown in the wrong time zone", subtitle: "high · found by V-7 · just now").selected() }
        Section("diagnosed · 1") { Row("#55 Roster import drops last row", subtitle: "high · code") }
      }
    }.padding(10).frame(width: 300).callout(1)
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "#58"); Text("Camera call time shown in the wrong time zone").font(.title3); Pill(text: "triage", tint: "#868e96") }
      HStack { IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "F-12.AC4"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2") }.callout(2)
      Text("Camera shows 04:30: the call time is shown in my Mac's time zone, not the location's.").font(.callout)
      HStack { Chip("camera-0430.png"); Chip("run-0412.log") }
      Text("Next action: Confirm triage (Developer ben)").font(.caption).foregroundStyle(.secondary)
    }.padding(10).frame(maxWidth: .infinity)
  }
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Choose **Bugs** in the view picker, or press ⌘5. Bug **#58** is listed under **triage** with its priority and the item that found it (#1).
2. Check that its trace chips are the same as on the item (#2).
3. Leave it there. Developer `ben` sees the same row in the Inbox as 'Triage #58', confirms it, records the diagnosis (layer: code, requirement R-CAL-004) and has the fix built.

**Why:** You can see that your report reached the right desk with the trace intact, and what comes next, without chasing anyone.

**What happens:** The bug shows at triage, with its next action. Nothing here is yours to decide: confirming, diagnosing and approving the fix belong to the Developer.

**Without the app:** `sio issues list --type bug --label triage`

*Use case:* UC-TEST-03, UC-COR-01, UC-COR-02 · *Screens:* SCR-COR-01, DLG-COR-01

## Part 4 · Verify the fix

In three steps you re-run V-7 on the fixed build and pass it.

### Step 10 · Re-open V-7 on the new build

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Fix ready to verify", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { IDChip(id: "F-12"); Text("Call times per department").font(.title3); Text("Build 0.9.3 · commit b4d27e1").font(.caption).foregroundStyle(.secondary); Spacer(); Text("2 passed · 1 failed").font(.caption) }
    List {
      Section("Verification items") {
        Row("V-6 Roster order survives export", subtitle: "Passed · build 0.9.2 · dee")
        Row("V-7 Call time shown per department", subtitle: "Failed on 0.9.2 · bug #58 fixed in 0.9.3 · re-run").selected().callout(1)
        Row("V-8 Call time notification", subtitle: "Passed · build 0.9.2 · dee")
      }
    }
    HStack { IDChip(id: "V-7"); IDChip(id: "#58"); Pill(text: "in-review", tint: "#1c7ed6"); Spacer(); Button("Run item").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Back in Verify, open F-12. The header now shows build **0.9.3**; V-7 is marked as failed on 0.9.2 with its bug (#1).
2. Select **V-7** and press Return, or click **Run item** (#2).

**Why:** The fix is a new build; the item must be run again against it, not assumed.

**What happens:** The run view opens with fresh steps and a clean draft. The failed result stays in the item's history, and the earlier evidence is shown separately.

**Without the app:** `sio items status --work-item F-12`

*Use case:* UC-TEST-01 · *Screens:* SCR-TEST-01, SCR-TEST-02

### Step 11 · Run again and add new evidence

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — Re-run V-7", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { IDChip(id: "V-7"); Text("Call time shown per department").font(.title3); Pill(text: "failed", tint: "#e03131"); IDChip(id: "#58"); Text("Build 0.9.3").font(.caption).foregroundStyle(.secondary) }
    VStack(alignment: .leading, spacing: 4) {
      Checkbox("1  Open 'Harbor Lights' (Pittsburgh)", isOn: true)
      Checkbox("2  Set the Mac's time zone to Los Angeles", isOn: true)
      Checkbox("3  Open the call-time grid and read Camera", isOn: true).callout(1)
    }
    VStack(alignment: .leading, spacing: 4) { Text("Observed").font(.headline); TextField("What happened", text: "Camera shows 07:30 with the Mac in Los Angeles, as expected.").callout(2) }
    VStack(alignment: .leading, spacing: 4) {
      Text("Evidence").font(.headline)
      HStack { Chip("camera-0730.png · 190 KB").callout(3) }
      Text("Earlier runs: camera-0430.png, run-0412.log (do not count as new evidence)").font(.caption).foregroundStyle(.secondary)
    }
    HStack(spacing: 8) { Button("Pass").buttonStyle(.borderedProminent); Button("Fail and file bug…"); Button("Skip") }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Follow the steps again on build 0.9.3 and tick each (#1).
2. Type the new observation (#2).
3. Attach a new screenshot (#3).

**Why:** A failed item is not passed on the strength of old evidence; that would hide the bug it found.

**What happens:** Before you attach anything, **Pass** is disabled, and hovering shows 'Add new evidence to pass a failed item'. Once the new file is attached, **Pass** is enabled. The old screenshot and log stay visible but do not count.

**Without the app:** run the steps by hand against build 0.9.3.

*Use case:* UC-TEST-01, UC-TEST-02 · *Screens:* SCR-TEST-02

### Step 12 · Pass V-7

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "BuildItOut — V-7 passed", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { IDChip(id: "F-12"); Text("Call times per department").font(.title3); Spacer(); Text("3 of 3 passed").font(.caption).callout(2) }
    List {
      Row("V-6 Roster order survives export", subtitle: "Passed · build 0.9.2 · dee")
      Row("V-7 Call time shown per department", subtitle: "Passed · build 0.9.3 · dee · 15:20 · earlier: failed on 0.9.2, bug #58").selected()
      Row("V-8 Call time notification", subtitle: "Passed · build 0.9.2 · dee")
    }
    HStack(spacing: 8) { Button("Pass").buttonStyle(.borderedProminent).callout(1, alignment: .top); Button("Fail and file bug…"); Button("Skip") }
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Click **Pass** (or press ⌘↩) (#1).
2. Check the work item count: **3 of 3 passed** (#2).

**Why:** Your result closes the loop on the bug and tells the team that F-12 is ready for the next gate.

**What happens:** V-7 shows **Passed** on build 0.9.3 with your alias and the time; its history lists the earlier failure. The count of passed items for F-12 updates.

**Without the app:** `sio items result V-7 --outcome pass --observed 'Camera shows 07:30 with the Mac in Los Angeles, as expected.'`

*Use case:* UC-TEST-02 · *Screens:* SCR-TEST-02, SCR-TEST-01

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | SCR-TEST-01 (Test items) is only a stub in the design: how a work item is chosen and what each row shows is not drawn. | Major | Draw SCR-TEST-01 with the work-item list, item rows and the passed count. | Open — design gap |
| 3 | The design does not say that a requirement chip in Verify opens the Specification site in the viewer, or how the person returns to the item. | Minor | State that a chip's Open on site lands on the requirement and that ⌘[ goes back. | Open — design gap |
| 4 | Evidence cannot be attached through any client command; files are only stored beside the item's documents. | Minor | Add an evidence command to `sio items` and show its result in the run view. | Open — UXQ-1 |
| 6 | Nothing warns that Fail needs a plain observation before the sheet is useful; the draft sheet reuses whatever is typed. | Minor | Show a hint under Observed: 'This text becomes the bug report'. | Open — design gap |
| 8 | Disabled Pass after a failure has its reason only on hover; a first-time tester may not hover. | Minor | Show the reason as a line beside the button as well. | Open — UXR-TEST-001 |
| 9 | The Bugs view is the developer's desk; the design does not say whether a QA Tester may open it, or what is read-only. | Minor | Allow read-only access with the next action named. | Open — design gap |
| 10 | The design has no notice to the tester that a fix is built and the item should be re-run; the tester may poll. | Major | Add an inbox row 'Re-run item V-7' for the QA Tester when the fix is in review. | Open — design gap |
| 12 | UC-TEST-06, UC-TEST-07 and UC-COR-04 are still unwritten, so the regression item and the closing of the bug after Pass are not described. | Minor | Write UC-COR-04 and say who closes the bug. | Open — design gap |

## Screens that worked well

- **SCR-TEST-02 Item run:** steps, expected result, observation and evidence on one page, with one decision at the bottom.
- **DLG-TEST-01 File bug:** the trace is inherited and shown as chips, so the tester never retypes IDs.
- **UXR-TEST-001:** a failed item cannot be passed without new evidence, and the reason is given.
- **SCR-COR-01 Bug triage and diagnosis:** the bug keeps the same chips from report to fix, so the tester can follow it.
