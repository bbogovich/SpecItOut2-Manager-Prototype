---
title: "Spec Maintainer: turn pushed requirements into a released specification"
---
# Tutorial: Spec Maintainer — turn pushed requirements into a released specification

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-SM · **Journey:** JR-SM · **Apps:** SpecItOut

## What you will do

CallSheet is the example product. Its definition has just been applied, and the requirements for feature F-12 (call times per department) have been pushed into the specification project, CallSheet-Spec. You are the Specification Maintainer, alias `gus`. You take the batch, have an agent draft it, refine the drafts, raise one unclear passage as a question, and hand the change set to the architect. When the architect approves, the specification moves to a new version and you check what that makes suspect downstream.

By the end:

- the four requirements of F-12 (R-CAL-004 revised, R-CAL-009, R-CAL-010, R-CAL-011 new) are drafted, reviewed against their base and marked ready;
- the unclear phrase "within five seconds" in R-CAL-004 is a clarification (#64) in the F-12 batch, with its quote and the specification version attached;
- the architect has approved the change set and the specification has moved from 1.2.0 to 1.3.0;
- one suspect that the change raised downstream is confirmed as not affected, with your reason on record.

You do all of this in 13 steps.

## You need

| Item | Detail |
|---|---|
| Apps | SpecItOut, in the project CallSheet-Spec, which enables the `specitout` plugin (not `vibeitout`). The architect's decision is taken in SpecItOut too. |
| Projects | CallSheet ▸ CallSheet-Spec (specification 1.2.0, built from definition 0.4.0). CallSheet-macOS is in the workspace, read for the trace only. |
| Role | Specification Maintainer. **Acting as Specification Maintainer** shows in the toolbar; change it with ⌥⌘R if it shows another role. The architect, `ben`, holds the Specify gate; you never see **Approve change set…**. |
| Time | About 40 minutes of your own time. The agent runs and the architect's decision take as long as they take. |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

This tutorial is also a design review: the Usability review at the end collects what a new maintainer might stumble on.

## Part 1 · Pick up the batch

In three steps you find the pushed batch for F-12, read what it holds and start the agent that drafts it.

### Step 1 · Open the incoming batch from the Inbox

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Specification Maintainer").font(.title2); Text("2 items").font(.callout).foregroundStyle(.secondary); Spacer() }
    List {
      Section("CallSheet-Spec") {
        Row("New batch for F-12 in CallSheet-Spec", subtitle: "4 requirements · from definition 0.4.0 · 2 hours", detail: "SpecItOut").selected().callout(1)
        Row("Answer · #61 test case from CallSheet-macOS", subtitle: "edge test found a gap in R-CAL-002 · 1 day", detail: "SpecItOut")
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "ready to draft", tint: "#f08c00") }
    Text("4 requirements pushed from definition 0.4.0. Opening the row takes you to the Incoming list.").font(.caption)
  }
  .padding(10).frame(width: 300)
} terminal: {
AgentDock(tabs: ["Terminal"], lines: ["⏺ Waiting for a request"])
}
```

1. Double-click the row **New batch for F-12 in CallSheet-Spec** (#1). The window moves to the **Specify** view (⌘2) of CallSheet-Spec.

**Why:** The Inbox gathers everything that waits on you in every project, so a pushed batch finds you instead of you hunting for it.

**What happens:** SpecItOut shows **Specify** with the Incoming list as your home. The role in the toolbar reads **Acting as Specification Maintainer**.

**Without the app:** `sio issues list --type requirement --label triage` in CallSheet-Spec.

*Use case:* UC-SPEC-01, UC-NAV-02, UC-NAV-01 · *Screens:* SCR-SHELL-06, SCR-SPEC-02

### Step 2 · Read the batch and take it into drafting

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Incoming batches — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Incoming").font(.title2)
    Text("Batches from the definition").font(.headline)
    List {
      Row("F-12 · Call times per department", subtitle: "4 requirements · from definition 0.4.0 · 2 hours", detail: "ready to draft").selected().callout(1)
      Row("F-14 · Export a call sheet as PDF", subtitle: "3 requirements · from definition 0.5.0 · 1 day", detail: "held for architect")
      Row("F-9 · Shoot day calendar", subtitle: "2 requirements · drafting · spec-author working", detail: "drafting")
    }
    Text("Other incoming issues").font(.headline)
    List {
      Row("#61 test case · edge test found a gap in R-CAL-002", subtitle: "from CallSheet-macOS", detail: "triage")
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-12 batch").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "def 0.4.0", tint: "#868e96") }.callout(2)
    Text("R-CAL-004 call time per department (revision)").font(.caption)
    Text("R-CAL-009 default call time (new)").font(.caption)
    Text("R-CAL-010 night shoot call time (new)").font(.caption)
    Text("R-CAL-011 call time copy (new)").font(.caption)
    Button("Take into drafting").buttonStyle(.borderedProminent).callout(3, alignment: .top)
  }
  .padding(10).frame(width: 280)
} terminal: {
AgentDock(tabs: ["Spec author · F-9", "Terminal"], lines: ["⏺ sdd-specify F-9", "⏺ sio change validate 58  ok"])
}
```

1. Select the row **F-12 · Call times per department** (#1).
2. Read the inspector (#2): four requirements, one revision and three new, all stamped with definition 0.4.0.
3. Click **Take into drafting** (#3).

**Why:** The batch is the unit of work: everything F-12 needs, stamped with the definition version it came from. F-14 is held for the architect, so its button would be disabled.

**What happens:** The start sheet opens (next step).

**Without the app:** `sio issues show N` for each issue of the batch; the batch is the issues stamped with the same definition version in their `--spec-ref`.

*Use case:* UC-SPEC-01 · *Screens:* SCR-SPEC-02, DLG-SESS-01

### Step 3 · Start the spec-author agent

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Start agent session", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Start agent session").font(.title3).bold()
  HStack { Text("Item").frame(width: 110); IDChip(id: "F-12"); Text("Call times per department · 4 requirements").font(.callout) }
  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "sdd-specify") { Text("sdd-specify"); Text("sdd-revise") }.labelsHidden(); Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }
  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-Spec").font(.callout).monospaced() }
  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") }.labelsHidden() }
  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") }.labelsHidden() }
  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }
  Button("Review prompt…", systemImage: "doc.text").callout(1, alignment: .top)
  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Click **Review prompt…** (#1) to read what the agent will be told; it opens read-only beside the sheet.
2. Click **Start** (#2) (⌘↩).

**Why:** The sheet shows where the agent runs and that the folder and plugin are in order, so nothing starts in the wrong place. Starting an agent is not a gate; you still decide what it produces.

**What happens:** The batch's state becomes **Drafting**, the agent dock opens on a new tab **Spec author · F-12** and the session reports working.

**Without the app:** In the CallSheet-Spec folder start `claude` and ask for the skill: "Use sdd-specify on F-12". Unattended: `sio-delegate run … --prompt-file prompt.md --background`.

*Use case:* UC-SESS-01, UC-SPEC-01 · *Screens:* DLG-SESS-01, SCR-SESS-01

## Part 2 · Draft and review

In three steps you answer the agent when it waits for you, read each draft against its base, and send feedback on the one that fails the check.

### Step 4 · Answer the agent when it waits for you

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Agent dock — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Incoming").font(.title2)
    List {
      Row("F-12 · Call times per department", subtitle: "4 requirements · spec-author waiting for you", detail: "drafting").selected()
      Row("F-14 · Export a call sheet as PDF", subtitle: "3 requirements · from definition 0.5.0", detail: "held for architect")
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-12 batch").font(.headline)
    Pill(text: "drafting", tint: "#1c7ed6")
    Text("Spec author is waiting for you in the dock.").font(.caption)
  }
  .padding(10).frame(width: 280)
} terminal: {
VStack(alignment: .leading, spacing: 4) {
  HStack(spacing: 8) {
    HStack(spacing: 5) { Circle().fill("#f08c00").frame(width: 8, height: 8); Text("Spec author · F-12").font(.caption).bold() }.padding(.horizontal, 8).background("#fff4e0").border("#f08c00").cornerRadius(5).callout(1)
    Text("Terminal").font(.caption)
    Spacer()
    Text("⌃`").font(.caption).foregroundStyle(.secondary)
  }
  HStack(spacing: 8) { Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00"); Text("Waiting for you. Claude asks for permission to run a command; answer in the terminal below.").font(.caption) }.padding(4).background("#fff4e0")
  TerminalPane(lines: ["⏺ sio change start 62 R-CAL-004 --new R-CAL-009=… --new R-CAL-010=… --new R-CAL-011=…", "  Do you want to run this command?", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No"]).callout(2)
}
.padding(6)
}
```

1. Click the amber tab **Spec author · F-12** (#1). It was flashing in the sidebar, the dock and the Inbox.
2. Read the command in the terminal and answer it yourself by typing in the terminal (#2).

**Why:** The app never answers a permission or trust prompt for you; the terminal is the agent's own screen and your typing is the only input it receives.

**What happens:** The dot turns green again, the agent drafts clauses, prose and test cases on a working branch, the spec-reviewer passes the items it can, and the checker runs. When the agent finishes, the change set opens in the change-set review.

**Without the app:** Answer in the terminal where the session runs; for a delegated run stopped at `needs-input`, `sio-delegate answer <id> --answer-file answer.md`.

*Use case:* UC-SESS-03, UC-SESS-02 · *Screens:* SCR-SESS-01, SCR-SHELL-06

### Step 5 · Review each draft against its base

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-12").font(.title2)
      Pill(text: "1 item failing", tint: "#e03131")
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
    }
    HStack(alignment: .top, spacing: 10) {
      List {
        Row("R-CAL-004 revision", subtitle: "3 clauses changed · 2 test cases", detail: "reviewed").selected().callout(1)
        Row("R-CAL-009 new", subtitle: "5 clauses · 3 test cases", detail: "reviewed")
        Row("R-CAL-010 new", subtitle: "4 clauses · 2 test cases", detail: "reviewed")
        Row("R-CAL-011 new", subtitle: "check: C3 names no condition", detail: "failing")
      }.frame(width: 300)
      VStack(alignment: .leading, spacing: 6) {
        HStack { IDChip(id: "R-CAL-004"); Text("Base 1.2.0 → draft").font(.caption).foregroundStyle(.secondary) }
        Text("− C2: The calendar stores one call time for each shoot day.").font(.caption).foregroundStyle("#e03131")
        Text("+ C2: The calendar stores one call time for each department on a shoot day.").font(.caption).foregroundStyle("#2f9e44")
        Text("  C3: A call time is a time of day in the shoot's time zone.").font(.caption)
        Text("+ C4: Changing a call time notifies the department within five seconds.").font(.caption).foregroundStyle("#2f9e44")
        Text("+ TC-CAL-011: A department with no call time inherits the day's default.").font(.caption).foregroundStyle("#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).callout(2)
    }
    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    Text("spec-reviewer: passed 3 of 4").font(.caption)
    Text("Check: 1 finding").font(.caption)
    Text("Will become suspect: SCR-DEF-03, TC-MAC-30").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 250)
} terminal: {
AgentDock(tabs: ["Spec author · F-12", "Terminal"], lines: ["⏺ sio change validate 62", "  R-CAL-011 C3: names no condition"])
}
```

1. Select the item **R-CAL-004 revision** (#1).
2. Read the diff (#2): removed lines are red with a minus, added lines green with a plus; the prose and the test cases are compared the same way. Check that the new clause C4 says what the feature asked for. Use **Edit** to fix a word in place if you want to.

**Why:** You review every requirement of the change set as a diff against its base, never as a fresh text, so you see exactly what the architect will be asked to approve.

**What happens:** The inspector lists the evidence: the reviewer passed 3 of 4 and the checker has one finding on R-CAL-011, which is excluded from the decision until it is ready. It also names what will become suspect: **SCR-DEF-03** and **TC-MAC-30**.

**Without the app:** `sio-docs show R-CAL-004 --history`; the diff is `sio-docs changes 1.2.0 1.3.0 --each --why` after apply, and `sio change validate 62` for the check.

*Use case:* UC-SPEC-02, UC-DOC-04 · *Screens:* SCR-SPEC-03, SCR-DOC-03

### Step 6 · Send feedback on the draft that fails

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Comment and reply", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack { Text("Comments on").font(.caption); IDChip(id: "R-CAL-011") }
  VStack(alignment: .leading, spacing: 4) {
    Text("agent spec-author · 3 min ago").font(.caption).foregroundStyle(.secondary)
    Text("Drafted C3 from the batch.").font(.callout)
  }
  TextEditor(text: "C3 must name the condition: the call time is copied only when the day has a default. Please add it and a test case.").frame(height: 54).callout(1)
  HStack {
    SegmentedControl(items: ["Feedback to agent", "Comment"], selected: 0).callout(2)
    Spacer(); Button("Cancel"); Button("Send  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top)
  }
}
.padding(12).frame(width: 440)
```

1. With **R-CAL-011** selected, click **Comment…** in the inspector and type the correction (#1).
2. Make sure the control reads **Feedback to agent**, not **Comment** (#2).
3. Click **Send** (#3) (⌘↩).

**Why:** A failing check blocks **Mark ready**. Feedback to the agent is the quickest fix; a plain comment would only leave a note for people.

**What happens:** The issue is labelled `feedback-provided`; the agent revises in its tab, the checker runs again, and R-CAL-011 returns as **reviewed** with a clean check.

**Without the app:** `sio issues comment N --body "…"` and `sio issues label N --set feedback-provided`; then `sio change validate 62`.

*Use case:* UC-SPEC-02, UC-SESS-03 · *Screens:* DLG-CMN-02, SCR-SPEC-03, SCR-SESS-01

## Part 3 · Annotate an unclear passage

In three steps you select the phrase that bothers you in the rendered specification, write the question, and file it so it joins the F-12 batch.

### Step 7 · Select the unclear phrase in the rendered specification

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Specification document — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Specification 1.3.0 draft ▸ Calendar ▸ Call times").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Pill(text: "change-set preview", tint: "#868e96")
      Button("Annotations", systemImage: "bubble.left")
    }
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "R-CAL-004"); Text("Call time per department").font(.title3) }
      Text("The calendar stores one call time for each department on a shoot day.").font(.callout)
      Text("Changing a call time notifies the department within five seconds.").font(.callout).background("#fff3bf").callout(1)
      HStack { Button("Annotate  ⇧⌘A").buttonStyle(.borderedProminent).callout(2, alignment: .top); Text("on the selection").font(.caption).foregroundStyle(.secondary) }
      Text("TC-CAL-011  A department with no call time inherits the day's default.").font(.caption).foregroundStyle(.secondary)
    }.padding(10).border(.separator).cornerRadius(6)
    Text("Rendered from the specification site. Select text to annotate.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    SegmentedControl(items: ["Annotations", "History", "Cited by"], selected: "Annotations")
    Text("No annotations on this requirement yet.").font(.caption).foregroundStyle(.secondary)
    Text("History: 1.2.0 revision · 1.0.0 added").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 280)
} terminal: {
AgentDock(tabs: ["Spec author · F-12", "Terminal"], lines: ["⏺ revised R-CAL-011", "⏺ sio change validate 62  ok"])
}
```

1. Click the chip **R-CAL-004** anywhere in the app to open it here, then select the words "within five seconds" (#1).
2. Click **Annotate** at the selection, or press ⇧⌘A (#2).

**Why:** "Within five seconds" does not say from what moment, or for which devices. You are the reader who spotted it, and the question should keep the exact words it is about.

**What happens:** The annotation composer opens beside the selection.

**Without the app:** `sio-docs build` builds the site; the annotation itself has no command until it is filed (next steps).

*Use case:* UC-SPEC-03, UC-DOC-02 · *Screens:* SCR-SPEC-01, SCR-DOC-01

### Step 8 · Write the question in the composer

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Annotation composer", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Annotate passage").font(.title3).bold()
  VStack(alignment: .leading, spacing: 2) {
    Text("Specification 1.3.0 draft · calendar/call-times · R-CAL-004 C4").font(.caption).foregroundStyle(.secondary)
    Text("“Changing a call time notifies the department within five seconds.”").font(.callout).padding(8).background("#fff4e0").cornerRadius(6)
  }
  HStack { Text("Kind").frame(width: 90); Picker("Kind", selection: "Clarification") { Text("Comment"); Text("Clarification"); Text("Change request"); Text("Page note"); Text("Prompt for an agent") }.labelsHidden().callout(1) }
  HStack { Text("Project").frame(width: 90); Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet Definition") }.labelsHidden() }
  VStack(alignment: .leading, spacing: 2) { Text("Comment"); TextEditor(text: "Five seconds from what: the edit, or the save? And on every device, or only those online?").frame(height: 80).callout(2) }
  HStack { Button("Delete").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Save draft").callout(3, alignment: .top); Button("File…").buttonStyle(.borderedProminent) }
}
.padding(16).frame(width: 560)
```

1. Set **Kind** to **Clarification** (#1); the project is CallSheet-Spec.
2. Type the question in the body (#2).
3. Click **Save draft** (#3).

**Why:** The quote, the page and heading path and the specification version travel with the note, so whoever answers sees the exact passage even if the text later changes.

**What happens:** The annotation is saved on this machine only and shows highlighted on the page as **unfiled**. Nothing has been sent anywhere, and quitting the app does not lose it.

**Without the app:** `sio notes add --page specification/calendar/R-CAL-004 --anchor-json '{…}' --body "…"` files a note directly; an unfiled draft has no equivalent.

*Use case:* UC-DOC-02, UC-SPEC-03 · *Screens:* DLG-DOC-01, SCR-DOC-01

### Step 9 · File it as a clarification

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Specification document — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Specification 1.3.0 draft ▸ Calendar ▸ Call times").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Pill(text: "change-set preview", tint: "#868e96")
      Button("Annotations", systemImage: "bubble.left")
    }
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "R-CAL-004"); Text("Call time per department").font(.title3) }
      Text("The calendar stores one call time for each department on a shoot day.").font(.callout)
      Text("Changing a call time notifies the department within five seconds.").font(.callout).background("#fff3bf")
      Text("TC-CAL-011  A department with no call time inherits the day's default.").font(.caption).foregroundStyle(.secondary)
    }.padding(10).border(.separator).cornerRadius(6)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    SegmentedControl(items: ["Annotations", "History", "Cited by"], selected: "Annotations")
    VStack(alignment: .leading, spacing: 4) {
      HStack { Pill(text: "unfiled", tint: "#f08c00"); Text("gus").font(.caption) }
      Text("\"within five seconds\" — five seconds from what: the edit, or the save?").font(.caption)
      Button("File as clarification").buttonStyle(.borderedProminent).callout(1, alignment: .top)
    }.padding(8).border(.separator).cornerRadius(6)
  }
  .padding(10).frame(width: 280)
} terminal: {
AgentDock(tabs: ["Terminal"], lines: ["⏺ sio issues create --type clarification --anchor-json …", "  created #64"])
}
```

1. Click **File as clarification** on the unfiled note in the **Annotations** tab (#1).

**Why:** Filing is what turns a private note into work: a clarification issue that carries the note, the quote, the anchor and a citation of R-CAL-004.

**What happens:** The app creates the issue (#64). The note turns **filed** and shows the chip **#64**, and the clarification appears in the F-12 batch in **Incoming** under the work item it serves. If `sio` fails, the note stays unfiled with the failed command and **Retry**.

**Without the app:** `sio issues create --type clarification --anchor-json '{…}' --title "…"` (or `sio notes promote ID --type clarification --title "…"`).

*Use case:* UC-SPEC-03, UC-DOC-03 · *Screens:* SCR-SPEC-01, DLG-DOC-01, SCR-SPEC-02

## Part 4 · Ready, approved, applied, checked

In four steps you mark the drafts ready, watch the architect's approval and the apply arrive, and clear a downstream suspect.

### Step 10 · Mark the drafts ready

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-12").font(.title2)
      Pill(text: "drafts reviewed", tint: "#1c7ed6")
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
    }
    HStack(alignment: .top, spacing: 10) {
      List {
        Row("R-CAL-004 revision", subtitle: "3 clauses changed · 2 test cases · #64 open", detail: "ready")
        Row("R-CAL-009 new", subtitle: "5 clauses · 3 test cases", detail: "ready")
        Row("R-CAL-010 new", subtitle: "4 clauses · 2 test cases", detail: "ready")
        Row("R-CAL-011 new", subtitle: "check clean after revision", detail: "reviewed").selected().callout(1)
      }.frame(width: 300)
      VStack(alignment: .leading, spacing: 6) {
        HStack { IDChip(id: "R-CAL-011"); Text("Base 1.2.0 → draft").font(.caption).foregroundStyle(.secondary) }
        Text("+ C3: The calendar copies a call time to a day that has none only when the day has a default.").font(.caption).foregroundStyle("#2f9e44")
        Text("+ TC-CAL-012: A day with no default keeps its call times empty.").font(.caption).foregroundStyle("#2f9e44")
        HStack { Button("Edit"); Button("Comment…"); Spacer(); Button("Mark ready").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Evidence").font(.headline)
    Text("spec-reviewer: passed 4 of 4").font(.caption)
    Text("Check: clean").font(.caption)
    Text("Will become suspect: SCR-DEF-03, TC-MAC-30").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 250)
} terminal: {
AgentDock(tabs: ["Spec author · F-12", "Terminal"], lines: ["⏺ sio change validate 62  ok", "⏺ sio issues label 66 --set ready --actor human:gus"])
}
```

1. Select **R-CAL-011**, now reviewed with a clean check (#1); do the same for any item still **reviewed**.
2. Click **Mark ready** (#2).

**Why:** Marking ready is your proposal to the architect, not a decision. It is available only on a reviewed item whose check is clean, so the architect never receives a draft that fails.

**What happens:** Each issue is labelled `ready`. When every item is ready the header reads **ready for approval**, and the architect's Inbox gains the row **Approve change set for F-12**. The open clarification #64 travels with the batch.

**Without the app:** `sio issues label N --set ready` for each issue, after `sio change validate N`.

*Use case:* UC-SPEC-02, UC-SPEC-04 · *Screens:* SCR-SPEC-03

### Step 11 · See the approval and the apply arrive

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Change set review — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Specification Maintainer", selection: "  Specification 1.2.0", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Change set for F-12").font(.title2)
      Pill(text: "approved by ben", tint: "#2f9e44").callout(1)
      Text("1.2.0 → 1.3.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
    }
    List {
      Row("R-CAL-004 revision", subtitle: "applying · sdd-apply writing the change record", detail: "applying").callout(2)
      Row("R-CAL-009 new", subtitle: "applied", detail: "applied")
      Row("R-CAL-010 new", subtitle: "applying", detail: "applying")
      Row("R-CAL-011 new", subtitle: "approved", detail: "approved")
    }
    Text("Approved by ben as Architect. Specification 1.3.0 is being built.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Decision").font(.headline)
    Text("Specification change set approved").font(.caption)
    Text("ben · Architect · today 14:12").font(.caption).foregroundStyle(.secondary)
    Text("One decision recorded per issue.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 250)
} terminal: {
AgentDock(tabs: ["Apply · F-12", "Terminal"], lines: ["⏺ sdd-apply F-12", "  change records written · version 1.2.0 → 1.3.0", "  site rebuilt · branch merged · issues closed"]).callout(3)
}
```

1. Watch the header (#1). While the architect works, the Inbox row **Approve change set for F-12** sits with them; ben opens it with ⌘↩ and decides in the gate sheet.
2. Watch the item list (#2): each issue goes from **approved** to **applying** to **applied**.
3. Open the **Apply · F-12** tab in the dock if you want to follow the agent (#3).

**Why:** You do not approve, and the agent never does. The architect reads the same diffs and the reviewer's pass in the gate sheet, which states the new version and the items that become suspect, and decides in his own role.

**What happens:** The architect's decision is recorded per issue as `human:ben` with the role Architect. An apply entry is queued and the agent runs `sdd-apply`: it writes the change records, raises the version to **1.3.0**, rebuilds the site, merges the working branch and closes the issues. The Inbox rows leave and the review shows **1.3.0** with every item **applied**. If the apply fails, the Inbox shows **Apply failed** and the issue stays approved.

**Without the app:** `sio change validate N`, `sio issues label N --set approved --actor human:ben`, then `sio issues enqueue --action apply N` with the skill sdd-apply, or `sio change apply N --bump minor --summary "…"`.

*Use case:* UC-SPEC-04, UC-GATE-01 · *Screens:* SCR-SPEC-03, DLG-GATE-01, SCR-SESS-01

### Step 12 · Check the suspects downstream

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gaps and suspects — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-Spec", views: ["Define", "Specify", "Release", "Trace"], view: "Trace", role: "Specification Maintainer", selection: "Trace", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Gaps and suspects").font(.title2); Spacer(); Picker("Show", selection: "Suspects") { Text("Suspects (2)"); Text("Gaps (5)") }.pickerStyle(.segmented).callout(1) }
    List {
      Row("SCR-DEF-03 · Call-time grid", subtitle: "cites R-CAL-004 pinned 1.2.0, now 1.3.0", detail: "UX Designer")
      Row("TC-MAC-30 · Call-time list keeps department order", subtitle: "CallSheet-macOS · cites R-CAL-004 pinned 1.2.0, now 1.3.0", detail: "Developer").selected().callout(2)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Upstream change").font(.headline)
    IDChip(id: "R-CAL-004")
    Text("C2 changed: one call time per shoot day → one per department on a shoot day").font(.callout).callout(3)
    Text("TC-MAC-30 cites R-CAL-004 C3, which is unchanged.").font(.caption).foregroundStyle(.secondary)
    HStack { Button("Confirm…").buttonStyle(.borderedProminent).callout(4, alignment: .top); Button("Revise…") }
  }
  .padding(10).frame(width: 300)
} terminal: {
AgentDock(tabs: ["Terminal"], lines: ["⏺ sio-docs suspects --json", "  2 suspects after specification 1.3.0"])
}
```

1. Open the **Trace** view and set **Show** to **Suspects (2)** (#1).
2. Select **TC-MAC-30** (#2).
3. Read the upstream change in the inspector (#3): the test case cites C3 of R-CAL-004, and C3 did not change.
4. Click **Confirm…** (#4) (⌘↩). Leave **SCR-DEF-03** alone: the grid really does change, so its owner revises it.

**Why:** A change to a requirement makes everything that cites it suspect until a person says it still holds. You made the change, so you are the person best placed to say whether a test case is untouched.

**What happens:** The inspector shows the comparison with the cited clauses. The confirmation sheet opens (next step).

**Without the app:** `sio-docs suspects --json`; `sio-docs lens R-CAL-004`.

*Use case:* UC-TRC-04, UC-TRC-03, UC-SPEC-06 · *Screens:* SCR-TRC-02, SCR-TRC-01

### Step 13 · Confirm it as not affected

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Confirm suspect", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Confirm that TC-MAC-30 still holds").font(.title3).bold()
  HStack { IDChip(id: "TC-MAC-30"); Text("cites"); IDChip(id: "R-CAL-004"); Text("changed in specification 1.3.0").font(.caption).foregroundStyle(.secondary) }
  VStack(alignment: .leading, spacing: 2) { Text("Why nothing needs to change"); TextEditor(text: "The test checks department order in the list, which is clause C3 of R-CAL-004; only C2 and the new C4 changed.").frame(height: 70).callout(1) }
  Text("This repins TC-MAC-30 to specification 1.3.0 and posts the reason on issue #57, as Specification Maintainer (gus).").font(.caption).foregroundStyle(.secondary).callout(2)
  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. Type one sentence saying why nothing needs to change (#1).
2. Read what will happen (#2): the repin and where your reason is posted, in your role and alias.
3. Click **Confirm** (#3) (⌘↩).

**Why:** One sentence of reason is the price of saying nothing needs to change. It is a person's decision; no agent command repins.

**What happens:** TC-MAC-30 is repinned to 1.3.0, your reason is posted as a comment on its issue with `human:gus` and the role Specification Maintainer, and the row leaves the list, which now reads **Suspects (1)**. The specification is released; SCR-DEF-03 stays with its owner.

**Without the app:** `sio-docs repin TC-MAC-30`, then `sio issues comment 57 --body "…"`.

*Use case:* UC-TRC-04 · *Screens:* DLG-TRC-01, SCR-TRC-02

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | The Inbox row for a batch has no stated primary action. Rows for gates use **Decide…**; a batch row needs a different one, and the design only says "opens in place". | Minor | Name the button (for example **Open batch**) in SCR-SHELL-06 for rows that are not gates. | Open — design gap |
| 2 | The F-14 batch is "held for architect" with a disabled button; the reason is in the inspector but a first-time maintainer may think the app is stuck. | Minor | Show the reason on the row itself and name the architect who must act. | Open — SCR-SPEC-02 states it only in the inspector |
| 3 | Two clicks (**Take into drafting**, then **Start**) for one intent, and the skill picker offers `sdd-specify` and `sdd-revise` without saying which fits a batch of one revision and three new items. | Minor | Default the skill from the batch's mix and say so in one line. | Open — DLG-SESS-01 |
| 4 | The permission question appears in a terminal the maintainer did not open; the Inbox row and flashing tab carry the signal, but the answer is typed, not clicked. | Minor | Keep the waiting banner wording and link it to the Inbox row. | Closed — SCR-SESS-01, UXR-SESS-001 |
| 5 | The maintainer sees no **Approve change set…**; the header should say who approves and what is outstanding. | Minor | The read-only state names the Architect (state read-only of SCR-SPEC-03); show the architect's alias. | Open — alias not specified |
| 6 | **Feedback to agent** and **Comment** are one segmented control; sending the wrong one leaves the failing item untouched and nothing says so. | Major | Default to **Feedback to agent** when the item is failing, and say after sending which one was sent. | Open — DLG-CMN-02 (the mockup selects the other segment) |
| 7 | The design renders the specification **as built at a version** (SCR-SPEC-01), but the drafts live on a working branch. The tutorial assumes a change-set preview; the design only has the check-and-preview use case as a stub. | Major | Specify how a draft is previewed and annotated (UC-SPEC-11) and which version the annotation records. | Open — design gap (UC-SPEC-11 unwritten) |
| 7 | Two shortcuts started annotation: ⌘⌥M in UC-SPEC-03 and ⇧⌘A (the **Annotate** toggle) in UC-DOC-02. | Minor | Keep one, or document both as the same action. | Fixed — one shortcut, ⇧⌘A (APP-6) |
| 8 | The composer's mockup defaults **Kind** to **Change request** and ends in **File…**; the specification flow saves a draft and files from the side pane. Two routes to the same issue. | Minor | In a specification project default **Kind** to **Clarification** and say that **File…** equals **File as clarification**. | Open — DLG-DOC-01 vs UC-SPEC-03 |
| 9 | UC-DOC-03 files a clarification as a `needs-clarification` question; UC-SPEC-03 files a specification issue of type clarification. It is not stated whether #64 blocks the batch or who answers it. | Major | Decide the label, the owner (architect or product owner) and whether it blocks **Mark ready**. | Open — design gap |
| 11 | The journey has the maintainer applying the change set; UC-SPEC-04 has the apply start automatically after the architect's approval, and no Inbox row tells the maintainer that it happened. | Major | State who starts the apply, and add an "approved" or "applied" row or notification for the maintainer. | Open — design gap (SCR-SHELL-06 lists only waiting decisions) |
| 12 | The suspects are owned by others; Trace lists them by owner but cannot filter to "caused by my change set". | Minor | Add a filter by upstream change or change set. | Open — SCR-TRC-02 |
| 13 | Confirming an item you do not own is allowed (acting role recorded), but the sheet does not say that the owner is notified. | Minor | Add a line naming the owner and that they see the confirmation. | Open — DLG-TRC-01 |
| 5–13 | The mockups show SCR-DEF-03 and SCR-12 inconsistently as the suspect design item. | Minor | Use one ID in SCR-SPEC-03 and SCR-TRC-02. | Open — mockup data |

## Screens that worked well

- **Incoming batches (SCR-SPEC-02)**: one list holds the batches, their states and the other incoming issues, so the maintainer's day starts in one place, and "held for architect" explains itself.
- **Change set review (SCR-SPEC-03)**: the diff against the base, the item states and the evidence in one view; the exclusion notice makes a failing draft impossible to miss.
- **Annotation composer (DLG-DOC-01)**: the quote on top keeps the person looking at the exact words, and a saved draft survives quitting.
- **Confirm suspect (DLG-TRC-01)**: it states the repin and where the reason goes, in the person's own role and alias, before anything is written.
