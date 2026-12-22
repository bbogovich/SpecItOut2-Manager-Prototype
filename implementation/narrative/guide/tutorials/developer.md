---
title: "Developer: take a work item from batch to sign-off"
---
# Tutorial: Developer — take a work item from batch to sign-off

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-DEV · **Journey:** JR-DEV · **Apps:** BuildItOut (with a glance at the inbox, which also shows rows owned by SpecItOut)

## What you will do
You are **ben**, the developer on **CallSheet**, a product for planning film-shoot call times. Its specification is approved, and the queue-analyst agent has cut work item **F-12 Call times per department** into four implementation issues, #41 to #44, in **CallSheet-macOS**. You take that work item all the way from the batch to sign-off in BuildItOut.

By the end, you will have:

- accepted the batch and run the queue, one implementer session per issue;
- answered an agent's question so that its issue could continue;
- read the hand-off evidence of issue #41, and reviewed and approved F-12 by requirement, bound to the exact code tree you read;
- triaged and diagnosed a bug that QA sent back as a code fault;
- signed off the verified issues and closed them.

This takes 15 steps in 5 parts.

## You need
| Item | Detail |
|---|---|
| Apps | BuildItOut (all steps). SpecItOut only appears as the owner of some inbox rows; you never need to open it. CallSheet-macOS is a SpecItOut project, so it enables the `specitout` plugin in its `.claude/settings.json`. |
| Projects | **CallSheet-macOS** (implementation tier), with CallSheet-Spec at specification 1.2.0 as its upstream. The agents run in the CallSheet-macOS folder, which Claude already trusts. |
| Role | **Developer** (you hold only this role in the project; the toolbar shows **Acting as Developer**). Every decision you take is recorded as `human:ben`, Developer. Review approval also needs the reviewer role, which the Developer holds. |
| Time | About 25 minutes of your attention. The agents' runs add their own time, and you do not have to watch them. |

## Reading the screens
Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.
- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Triage and accept the batch
In three steps you see what to do next, check what else waits on you, and plan the batch of F-12.

### Step 1 · Open the queue and read what is next

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Queue").font(.title2)
      Spacer()
      Button("Add task", systemImage: "plus")
      Button("Run next", systemImage: "play.fill")
      Button("Start queue", systemImage: "forward.fill").buttonStyle(.borderedProminent)
    }
    HStack(spacing: 6) {
      Image(systemName: "arrow.right.circle")
      Text("Next: accept the batch for F-12, then start the queue").font(.callout)
    }.padding(6).border(.separator).cornerRadius(6).callout(1)
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-12"); Text("Call times per department").font(.headline)
        Text("4 issues · 4 ready").font(.caption).foregroundStyle(.secondary)
        Spacer()
        Button("Accept batch…").buttonStyle(.borderedProminent).callout(2, alignment: .top)
      }
      Text("Batch of 4 issues filed by queue-analyst, not accepted").font(.callout).padding(6).border(.separator).cornerRadius(6)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Needs review").font(.headline)
      HStack(spacing: 8) { Text("#46 Crew photo upload fails"); Pill(text: "triage", tint: "#868e96"); Spacer(); Button("Triage") }
    }.callout(3)
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Queue by work item").font(.headline)
    Text("Select a row to read the issue.").font(.caption).foregroundStyle(.secondary)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Read the **Next** strip (#1): it names the one action for the whole project.
2. Note the **Accept batch…** button on the F-12 band (#2). The band reads 'Batch of 4 issues filed by queue-analyst, not accepted'.
3. Glance at **Needs review** (#3): #46 sits at triage. Leave it for now; **Triage** would start the issue-reviewer agent on it through the start sheet.

**Why:** The Queue is your home view as Developer. It groups issues by work item and always tells you the next action, so you do not have to work it out from labels.

**What happens:** The queue lists F-12 with four issues at ready and no planned entries. **Start queue** is not yet useful, because nothing is planned.

**Without the app:** `sio issues list --label ready`, `sio issues list --label triage`, `sio plan` and `sio issues queue`; the sdd-review-issues skill does the triage in an agent session.

*Use case:* UC-IMPL-11 · *Screens:* SCR-IMPL-01

### Step 2 · Glance at the inbox

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Developer").font(.title2); Text("2 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }
    List {
      Section("CallSheet-macOS") {
        Row("Accept batch · F-12 Call times per department", subtitle: "4 issues filed by queue-analyst · waiting 1 h", detail: "BuildItOut").selected().callout(1)
      }
      Section("CallSheet-Spec") {
        Row("Approve · F-14 Crew availability calendar", subtitle: "specification change set · waiting 5 h", detail: "SpecItOut").callout(2)
      }
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "ready", tint: "#f08c00") }
    Text("4 issues at ready, each with spec references. The queue-analyst states: no open question.").font(.caption)
    Button("Accept batch…  ⌘↩").buttonStyle(.borderedProminent)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Click **Inbox** in the sidebar (⇧⌘I), then select the row **Accept batch · F-12 Call times per department** (#1). It is owned by BuildItOut, so you can act on it in place.
2. Look at the row **Approve · F-14 Crew availability calendar** (#2). Its owning app is **SpecItOut**, so its button reads **Open in SpecItOut**; it is not a Developer decision, so you leave it.

**Why:** The inbox is the same in every app. Rows owned by another app show that app's name, so you know at once what you can settle here and what you hand on.

**What happens:** The inspector shows the evidence for the selected row: four issues at ready and the queue-analyst's statement that no question is open. Nothing changes until you decide.

**Without the app:** `sio issues list --label ready` per project; the plugins have no inbox command yet, so the app composes it (UXQ-1).

*Use case:* UC-NAV-02, UC-NAV-11 · *Screens:* SCR-SHELL-06

### Step 3 · Accept the batch

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Accept batch — BuildItOut", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("Accept batch for F-12").font(.headline)
  Text("Planning these issues puts them in the queue. It does not approve them.").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 6) {
    Checkbox("#41 Add call-time grid · R-CAL-004, R-CAL-006 · high · wave 1", isOn: true)
    Checkbox("#42 Departments without a call time · R-CAL-007 · medium · wave 1", isOn: true)
    Checkbox("#43 Call-time rounding rule · R-CAL-005 · medium · wave 2 · after #41", isOn: true)
    Checkbox("#44 Export the call sheet to PDF · R-CAL-010 · medium · wave 3 · after #41", isOn: true)
  }.callout(1)
  VStack(alignment: .leading, spacing: 4) {
    Text("queue-analyst: open questions").font(.subheadline)
    Text("None. All four issues cite their requirements, and the dependencies form a chain without a cycle.").font(.callout)
  }.padding(8).border(.separator).cornerRadius(6)
  HStack {
    Spacer()
    Button("Cancel")
    Button("Accept batch").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

1. Check the four ticked issues (#1): requirement, priority, wave and dependencies. #43 and #44 wait for #41. You could untick an issue to leave it out.
2. Read the queue-analyst's statement of open questions: **None**. Click **Accept batch** (#2) (⌘↩).

**Why:** Accepting the batch is your confirmation that the cut matches the specification. It plans the issues; it does not approve them.

**What happens:** Each ticked issue gets a planned queue entry in dependency order and a comment 'Batch accepted by human:ben as Developer'. The sheet closes, and the issues stay at **ready** with **Run** as their next action.

**Without the app:** `sio issues enqueue --action implement --plan 41 42 43 44` in the order `sio plan` gives, then `sio issues comment 41 --actor human:ben` and so on; `sio issues queue` shows the result.

*Use case:* UC-IMPL-02 · *Screens:* DLG-IMPL-01, SCR-IMPL-01

## Part 2 · Run the queue and answer a question
In four steps you start the queue, watch the sessions, see an agent wait for you, and answer it.

### Step 4 · Start the queue

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Queue").font(.title2)
      Spacer()
      Button("Add task", systemImage: "plus")
      Button("Run next", systemImage: "play.fill")
      Button("Start queue", systemImage: "forward.fill").buttonStyle(.borderedProminent).callout(2, alignment: .top)
    }
    HStack(spacing: 6) {
      Image(systemName: "arrow.right.circle")
      Text("Next: run #41").font(.callout)
    }.padding(6).border(.separator).cornerRadius(6)
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-12"); Text("Call times per department").font(.headline)
        Text("4 issues · 4 ready · 4 planned").font(.caption).foregroundStyle(.secondary)
        Spacer(); Text("Next: run #41").font(.caption)
      }
      List {
        Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · high · wave 1 · ready, planned", detail: "Run").selected().callout(1)
        Row("#42 Departments without a call time", subtitle: "R-CAL-007 · medium · wave 1 · ready, planned", detail: "Run")
        Row("#43 Call-time rounding rule", subtitle: "R-CAL-005 · medium · wave 2 · ready, waits for #41", detail: "Wait for #41")
        Row("#44 Export the call sheet to PDF", subtitle: "R-CAL-010 · medium · wave 3 · ready, waits for #41", detail: "Wait for #41")
      }
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#41 Add call-time grid").font(.headline)
    HStack { Pill(text: "ready", tint: "#f08c00"); Pill(text: "entry planned", tint: "#868e96") }
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Check that **Run** on #41 (#1) is the next action; #42 can run in parallel in its own session later.
2. Click **Start queue** (#2).

**Why:** Start queue runs the planned entries in order, one new session each. It stops at the first question or failure, so you are never surprised by a runaway queue.

**What happens:** The app re-checks the gate of #41 (label, dependencies, no other run on it) and opens the **Start agent session** sheet.

**Without the app:** `sio issues dispatch 41`, then in the project folder `claude` running the sdd-implement skill with the issue and run ids from the hand-off.

*Use case:* UC-IMPL-03 · *Screens:* SCR-IMPL-01, DLG-SESS-01

### Step 5 · Start the implementer session

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Start agent session", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("Start agent session").font(.title3).bold()
  HStack { Text("Item").frame(width: 110); IDChip(id: "#41"); Text("Add call-time grid").font(.callout) }
  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }.labelsHidden(); Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }
  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }
  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") }.labelsHidden() }
  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") }.labelsHidden() }
  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }.callout(1)
  Button("Review prompt…", systemImage: "doc.text")
  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Read the trust line (#1): the folder is trusted and the `specitout` plugin is enabled. Skill **implement**, model and permission mode are the stage defaults.
2. Click **Start** (#2) (⌘↩).

**Why:** Each issue gets a fresh session with its own run id, so one issue's assumptions never leak into the next and its cost is its own.

**What happens:** A tab **Implementer · #41** opens in the agent dock and a row appears in the sidebar's **Agents** section, with a green dot. The agent marks the entry in-progress, writes failing tests, implements, makes the tests pass, updates the documents and has the challenger check the change. When it finishes, the entry is **done** and the issue is **in-review**; the queue then starts #42 in a new session.

**Without the app:** `sio issues dispatch 41`, then `claude` in the project folder: 'Use the implement skill on #41'.

*Use case:* UC-SESS-01, UC-IMPL-03 · *Screens:* DLG-SESS-01, SCR-SESS-01

### Step 6 · Notice the agent that waits for you

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Queue").font(.title2)
      Spacer()
      Button("Start queue · stops at first question", systemImage: "forward.fill")
    }
    HStack(spacing: 6) {
      Image(systemName: "arrow.right.circle")
      Text("Next: answer #43 on F-12").font(.callout)
    }.padding(6).border(.separator).cornerRadius(6)
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-12"); Text("Call times per department").font(.headline)
        Text("4 issues · 2 in-review · 1 needs-clarification · 1 ready").font(.caption).foregroundStyle(.secondary)
      }
      List {
        Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · high · in-review, entry done", detail: "Review")
        Row("#42 Departments without a call time", subtitle: "R-CAL-007 · medium · in-review, entry done", detail: "Review")
        Row("#43 Call-time rounding rule", subtitle: "R-CAL-005 · medium · needs-clarification, entry failed (clarification)", detail: "Answer…").callout(2)
        Row("#44 Export the call sheet to PDF", subtitle: "R-CAL-010 · medium · ready, waits for #43", detail: "Wait for #43")
      }
    }
    HStack(spacing: 14) {
      SessionRow(name: "Implementer", task: "#41 done", state: "idle")
      SessionRow(name: "Implementer", task: "#42 done", state: "idle")
      SessionRow(name: "Implementer", task: "#43 waiting for you", state: "waiting").callout(1)
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Inbox").font(.headline)
    Text("Agent waiting: Implementer · #43").font(.caption)
    Text("Answer · #43 needs-clarification").font(.caption)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Implementer · #43 (waiting)", "Terminal"], lines: ["⏺ Reading R-CAL-005", "  Parked a question on #43: rounding unit is not stated"])
}
```

1. The dot of **Implementer · #43** (#1) is amber and flashing, in the sidebar, in the dock tab and in the Agents list; the Inbox gained the row **Agent waiting: Implementer · #43**.
2. On the queue, #43 shows **needs-clarification**, **entry failed (clarification)** and the amber button **Answer…** (#2). #44 waits for #43, so the queue stopped here.

**Why:** A waiting agent costs time. The amber flashing dot, the Dock badge and the inbox row make it reachable from any app in one step, and the queue stops rather than running on without an answer.

**What happens:** #41 and #42 are at **in-review**. #43's agent parked a question: R-CAL-005 says call times are rounded but not to what unit.

**Without the app:** `sio issues queue --state active` and `sio issues list --label needs-clarification`; read the question on the issue with `sio issues show 43`.

*Use case:* UC-SESS-02, UC-SESS-03, UC-IMPL-05 · *Screens:* SCR-IMPL-01, SCR-SESS-01, SCR-SESS-02

### Step 7 · Answer the clarification question

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Answer clarification — BuildItOut", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer the question on").font(.headline); IDChip(id: "#43") }
  VStack(alignment: .leading, spacing: 4) {
    Text("implementer asked").font(.caption).foregroundStyle(.secondary)
    Text("R-CAL-005 says call times are rounded, but not to what unit. Round to 5 minutes, 15 minutes, or leave as typed?").font(.callout)
    HStack { IDChip(id: "R-CAL-005"); IDChip(id: "R-CAL-004") }
  }.padding(8).border(.separator).cornerRadius(6)
  DisclosureGroup("Issue context") {
    Text("Call-time rounding rule. Spec references: R-CAL-005 at spec 1.2.0.").font(.caption)
  }
  VStack(alignment: .leading, spacing: 4) {
    Text("Your answer").font(.subheadline)
    TextField("Answer", text: "Round to the nearest 5 minutes. Keep the typed value in the show file and round only when displaying and exporting.").frame(height: 70).callout(1)
  }
  HStack {
    Text("Recorded as a comment by ben, Developer").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel")
    Button("Send answer").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

1. Write your answer in the text field (#1). The agent's question and the requirements it cites are shown above it.
2. Click **Send answer** (#2) (⌘↩).

**Why:** A question only a person can settle belongs to you, and your answer is recorded under your alias and role.

**What happens:** The answer is added as a comment 'ben, Developer' and the label becomes **feedback-provided**. The row now reads **Review next**; you click it, **Start** the issue-reviewer agent (sdd-review-issues) in the start sheet, and it returns #43 to **ready**. You plan it again with the row's **Plan** action and click **Start queue**; #43 and then #44 run and reach **in-review**. All four issues of F-12 are now at in-review, and the inbox gains the row **Review work item F-12**.

**Without the app:** `sio issues comment 43 --body-file answer.md --actor human:ben`, `sio issues label 43 --set feedback-provided`, then sdd-review-issues, then `sio issues enqueue --action implement --plan 43`.

*Use case:* UC-IMPL-04, UC-SESS-03 · *Screens:* DLG-IMPL-02, SCR-IMPL-01

## Part 3 · Inspect, review and approve
In five steps you read an issue's hand-off evidence, review F-12 once by requirement, read a diff, and approve the review.

### Step 8 · Inspect the hand-off evidence of #41

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Issue detail — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Queue").font(.title2)
    List {
      Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · done", detail: "in-review").selected().callout(1)
      Row("#42 Departments without a call time", subtitle: "R-CAL-007 · done", detail: "in-review")
      Row("#43 Call-time rounding rule", subtitle: "R-CAL-005 · done", detail: "in-review")
      Row("#44 Export the call sheet to PDF", subtitle: "R-CAL-010 · done", detail: "in-review")
    }
  }.padding(12)
} inspector: {
  ScrollView {
    VStack(alignment: .leading, spacing: 10) {
      VStack(alignment: .leading, spacing: 4) {
        HStack { IDChip(id: "#41"); Pill(text: "in-review", tint: "#7048e8"); Pill(text: "high", tint: "#e8590c") }
        Text("Add call-time grid").font(.headline)
        Text("Queue entry: done · run r-41-a3f9 · 14 min").font(.caption).foregroundStyle(.secondary)
        Button("Review work item F-12").buttonStyle(.borderedProminent)
      }
      VStack(alignment: .leading, spacing: 4) {
        Text("Trace").font(.subheadline)
        HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "R-CAL-006"); IDChip(id: "TC-CAL-004.2") }
      }
      VStack(alignment: .leading, spacing: 4) {
        Text("Hand-off evidence").font(.subheadline)
        Label("Tests failing before: 6 of 6 · passing after: 6 of 6", systemImage: "checkmark.circle")
        Label("Documents commit present · rescan clean", systemImage: "checkmark.circle")
        Label("Challenger: no findings", systemImage: "checkmark.circle")
        Label("Ledger row for R-CAL-006: missing", systemImage: "exclamationmark.triangle")
      }.font(.caption).callout(2)
      VStack(alignment: .leading, spacing: 4) {
        Text("Cost").font(.subheadline)
        Text("implement 182k in / 21k out · challenge 40k in / 3k out").font(.caption)
        Text("Total 246k tokens · price not configured").font(.caption).foregroundStyle(.secondary)
      }.callout(3)
    }.padding(10)
  }.frame(width: 380)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Select **#41 Add call-time grid** (#1) and press Return. The issue detail opens in the inspector.
2. Read **Hand-off evidence** (#2): tests failing before (6 of 6) and passing after (6 of 6), the documents commit, the rescan, and the challenger's result. The row 'Ledger row for R-CAL-006: missing' is listed, not hidden.
3. Read **Cost** (#3): tokens by task, no price because pricing is not configured.

**Why:** Before you spend review time, you check that the agent did what the process asks: tests first, then code, then documents, then a challenger pass. Missing parts are shown as missing so they cannot slip past.

**What happens:** You see the trace chips (F-12, R-CAL-004, R-CAL-006, TC-CAL-004.2), the specification references at version 1.2.0 and the agent's hand-off comment. The commit and test rows open the diff.

**Without the app:** `sio issues show 41`, `sio-cost report --by task`, and `git log` for the documents commit.

*Use case:* UC-IMPL-06, UC-SESS-06 · *Screens:* SCR-IMPL-02

### Step 9 · Open the change map of F-12

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Review: change map — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Review", role: "Developer", selection: "CallSheet-macOS", inbox: 1) content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("To review").font(.headline)
      List {
        Row("F-12 Call times per department", subtitle: "4 issues in-review · 4 requirements · 1 day").selected().callout(1)
        Row("F-09 Crew roster import", subtitle: "2 of 5 issues in-review", detail: "not ready")
      }
    }.padding(10).frame(width: 260)
    VStack(alignment: .leading, spacing: 8) {
      HStack {
        IDChip(id: "F-12"); Text("Change map").font(.title3)
        Spacer()
        Text("5 of 8 nodes read · tree 7c1e90a").font(.caption).foregroundStyle(.secondary).callout(3)
        Button("Approve review…").buttonStyle(.borderedProminent)
      }
      HStack(spacing: 10) {
        Label("Tests 42 pass", systemImage: "checkmark.circle")
        Label("Documents check OK", systemImage: "checkmark.circle")
        Label("Challenger: 1 finding", systemImage: "exclamationmark.triangle")
      }.font(.caption)
      List {
        Section("R-CAL-004 Call time per department · #41") {
          Row("CallTimeGrid.swift", subtitle: "CallTimeGridView, rowFor(department:) · +96 −4", detail: "Open diff · read")
          Row("CallTime.swift", subtitle: "CallTime, validate() · +41 −0", detail: "Open diff · read")
        }.callout(2)
        Section("R-CAL-006 Call-time grid layout · #41") {
          Row("CallTimeGrid.swift", subtitle: "columnWidths · +22 −6", detail: "Open diff · not read")
        }
        Section("Changes with no requirement") {
          Row("Package.swift", subtitle: "adds target CallSheetCore · build file", detail: "Request correction…")
        }
      }
    }.padding(10).frame(maxWidth: .infinity)
  }
} inspector: {
EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Press ⌘3 (**Review**) and select **F-12 Call times per department** (#1).
2. Read the change map (#2): one group per requirement, with files and symbols and the lines added and removed. Changes with no requirement are listed apart.
3. Check the progress count and tree hash (#3): '5 of 8 nodes read · tree 7c1e90a'. **Approve review…** is disabled until every node is read.

**Why:** You review the work item once, by requirement, instead of issue by issue. The map shows what changed for each requirement and what changed for none.

**What happens:** The checks sit in the header: tests, documents check and the challenger's findings. F-09 is marked **not ready** because two of its issues are still in progress.

**Without the app:** The sdd-review skill in an agent session; `sio issues list --label in-review`; `git diff` per file. The plugins have no `sio review map` command, so the map is read from the pack the review-packer agent writes (UXQ-1).

*Use case:* UC-REV-01 · *Screens:* SCR-REV-01

### Step 10 · Open a diff and mark it read

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Diff viewer — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Review", role: "Developer", selection: "CallSheet-macOS", inbox: 1) content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("R-CAL-006 Call-time grid layout · #41").font(.headline)
      List {
        Row("CallTimeGrid.swift", subtitle: "columnWidths · +22 −6", detail: "Open diff · not read").selected()
        Row("Package.swift", subtitle: "build file", detail: "Open diff · not read")
      }
      HStack { Button("Mark read").buttonStyle(.borderedProminent).callout(3, alignment: .top); Button("Ask") }
    }.padding(10).frame(width: 440)
    VStack(alignment: .leading, spacing: 6) {
      HStack { Text("CallTimeGrid.swift").font(.headline); Spacer(); Picker("Range", selection: "Since base") { Text("Since base"); Text("Since last review"); Text("Since reviewed hash") }.callout(1); Button("Open in diff tool") }
      TerminalPane(lines: ["@@ columnWidths", "-    let widths = [120, 80]", "+    let widths = departments.map { columnWidth(for: $0) }", "+    // R-CAL-006: one column per department, min 72 pt", "   return widths"]).callout(2)
    }.padding(10).frame(maxWidth: .infinity)
  }
} inspector: {
EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Choose the range with the selector (#1); **Since base** is the default and fits a first review.
2. Read the changed lines (#2), scrolled to the symbol of the node.
3. Click **Mark read** (#3). Do the same for the other unread nodes, including **Package.swift** under 'Changes with no requirement'; it is a build file, so you accept it.

**Why:** The code is one click from the claim. Read marks are what unlock approval, so you cannot approve what you did not look at.

**What happens:** The count rises to 8 of 8 nodes read. Closing the viewer returns you to the map at the same node. Reading a diff writes nothing to the project.

**Without the app:** `git diff <base>...<head> -- Sources/CallSheet/CallTimeGrid.swift`, or `git difftool` with the same arguments.

*Use case:* UC-REV-12, UC-REV-03 · *Screens:* SCR-REV-03, SCR-REV-01

### Step 11 · Open the approval sheet

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Review: change map — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Review", role: "Developer", selection: "CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack {
      IDChip(id: "F-12"); Text("Change map").font(.title3)
      Spacer()
      Text("8 of 8 nodes read · tree 7c1e90a · no correction open").font(.caption).foregroundStyle(.secondary).callout(1)
      Button("Approve review…").buttonStyle(.borderedProminent).callout(2, alignment: .top)
    }
    HStack(spacing: 10) {
      Label("Tests 42 pass", systemImage: "checkmark.circle")
      Label("Documents check OK", systemImage: "checkmark.circle")
      Label("Challenger: 1 finding, answered", systemImage: "checkmark.circle")
    }.font(.caption)
    List {
      Section("R-CAL-004 Call time per department · #41") {
        Row("CallTimeGrid.swift", subtitle: "+96 −4", detail: "read")
        Row("CallTime.swift", subtitle: "+41 −0", detail: "read")
      }
      Section("R-CAL-006 Call-time grid layout · #41") {
        Row("CallTimeGrid.swift", subtitle: "columnWidths · +22 −6", detail: "read")
      }
      Section("Changes with no requirement") {
        Row("Package.swift", subtitle: "adds target CallSheetCore · build file", detail: "read")
      }
    }
  }.padding(10)
} inspector: {
EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Check the header (#1): '8 of 8 nodes read', no correction open, the same tree hash 7c1e90a.
2. Click **Approve review…** (#2) (⌘↩).

**Why:** Approval is a person's decision and it is bound to the tree you read. The button only wakes up when that precondition holds.

**What happens:** The gate sheet opens with the evidence and the consequences. If a commit had landed on the branch since you read it, the sheet would say 'Changed since you read it' and **Approve** would be disabled.

**Without the app:** Read the same evidence with `git rev-parse` of the work item's head and the pack's recorded hash.

*Use case:* UC-REV-06 · *Screens:* SCR-REV-01, DLG-GATE-01

### Step 12 · Approve the review

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Review gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline) }
  Text("Written by agent implementer · checked by challenger").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("8 of 8 nodes read · 1 change with no requirement (Package.swift, build file)").font(.caption)
    Text("Tests 42 pass · documents check OK · challenger: 1 finding, answered").font(.caption)
    Text("Bound to tree 7c1e90a").font(.caption).foregroundStyle(.secondary)
    Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus")
  }.padding(8).border(.separator).cornerRadius(6).callout(1)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· approve 4 issues of F-12 (#41, #42, #43, #44)").font(.caption)
    Text("· let the work item merge to main when its tree equals 7c1e90a").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Developer") { Text("Developer") }.labelsHidden() }
  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 48)
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. Read the evidence (#1): nodes read, the untraced change, the checks and the tree hash. **Open diff  ⌘D** is still available.
2. Click **Approve** (#2) (⌘↩). **Request changes** would open the correction sheet instead.

**Why:** This is the Implement stage's review gate. An agent can never set `approved`; only a person in this sheet can.

**What happens:** The app compares the current tree with 7c1e90a, finds them equal, and sets **approved** on each in-review issue under `human:ben`, with a comment naming the tree. The work item shows 'Approved, merge next' and a button to start sdd-verify through the start sheet. sdd-verify merges F-12 when the merged tree matches the reviewed hash and sets the issues to **verified**; they move to Verify.

**Without the app:** `sio issues label 41 --set approved --actor human:ben` for each issue, with a comment naming the reviewed tree; then the sdd-verify skill merges and sets verified.

*Use case:* UC-REV-06, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-REV-01

## Part 4 · A bug comes back
In two steps you triage a bug that QA filed against F-12 and diagnose its cause.

### Step 13 · Triage the bug

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Bug triage and diagnosis — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Bugs", role: "Developer", selection: "CallSheet-macOS", inbox: 2) content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Bugs").font(.headline)
      List {
        Section("triage · 2") {
          Row("#58 Camera call time blank after reopen", subtitle: "high · found by V-7 · 3 h").selected().callout(1)
          Row("#62 Crew photo upload fails", subtitle: "medium · exploratory · 1 day")
        }
        Section("diagnosed · 1") { Row("#55 Roster import drops last row", subtitle: "high · code") }
      }
    }.padding(10).frame(width: 300)
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "#58"); Text("Camera call time blank after reopen").font(.title3); Pill(text: "triage", tint: "#868e96") }
      HStack { IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2") }
      Text("Entering 07:30 for Camera and reopening the show leaves the Camera call time blank. Grip keeps 09:00.").font(.callout)
      HStack { Chip("reopen-camera-blank.png"); Chip("run-0412.log") }
    }.padding(10).frame(maxWidth: .infinity)
  }
} inspector: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Triage").font(.headline)
      LabeledContent("Priority", value: "high")
      LabeledContent("Work item", value: "F-12")
      HStack { Button("Confirm").buttonStyle(.borderedProminent).callout(2, alignment: .top); Button("Reject…"); Button("Triage with agent") }
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Diagnosis").font(.headline)
      Text("None yet.").font(.caption).foregroundStyle(.secondary)
    }
    Button("Diagnose…").buttonStyle(.borderedProminent)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Press ⌘5 (**Bugs**) and select **#58 Camera call time blank after reopen** (#1).
2. Read the report and the inherited trace (V-7, F-12, R-CAL-004, TC-CAL-004.2). Check priority **high** and work item **F-12**, then click **Confirm** (#2).

**Why:** QA's failed verification item became this bug and inherited its trace. Triage decides that it is real, how urgent it is and which work item it belongs to.

**What happens:** The bug stays at **triage**, and its next action becomes **Diagnose…**. **Reject…** (with a reason) or **Triage with agent** were the alternatives.

**Without the app:** `sio issues list --type bug --label triage`, `sio issues edit 58 --priority high --link …`.

*Use case:* UC-COR-01 · *Screens:* SCR-COR-01

### Step 14 · Diagnose it as a code fault

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Diagnosis — BuildItOut", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Diagnose").font(.headline); IDChip(id: "#58") }
  VStack(alignment: .leading, spacing: 4) {
    Text("Layer at fault").font(.subheadline)
    RadioGroup("Layer", selection: "code") {
      RadioButton("Code: the specification is right and the code is wrong")
      RadioButton("Specification: the requirement is wrong or missing")
      RadioButton("Architecture")
      RadioButton("Design")
      RadioButton("Definition")
    }
  }.callout(1)
  VStack(alignment: .leading, spacing: 4) {
    HStack { Text("Analysis").font(.subheadline); Spacer(); Button("Suggest", systemImage: "sparkles") }
    TextField("Analysis", text: "CallTimeGrid.rowFor(department:) drops a nil call time when the show is decoded; R-CAL-004 requires a call time to survive reopening.").frame(height: 64).callout(2)
  }
  VStack(alignment: .leading, spacing: 4) {
    Text("Requirements involved").font(.subheadline)
    HStack { IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Button("Add…") }
  }
  HStack { Spacer(); Button("Cancel"); Button("Record diagnosis").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Choose the layer **Code: the specification is right and the code is wrong** (#1).
2. Write the analysis (#2): `rowFor(department:)` drops a nil call time when the show is decoded, and R-CAL-004 requires it to survive reopening. Pick R-CAL-004 as the requirement involved.
3. Click **Record diagnosis** (#3) (⌘↩).

**Why:** Naming the layer comes before any fix. If the requirement had been wrong, you would raise a specification correction instead, and the bug would wait at spec-gap.

**What happens:** The analysis is added as a comment and the bug gets the label **diagnosed**. Its next action becomes **Make ready**; once ready, the fix joins the queue as an implementation issue and goes through the same run, review and approval you already know.

**Without the app:** `sio issues edit 58 --spec-ref R-CAL-004`, `sio issues comment 58 --body-file analysis.md`, `sio issues label 58 --set diagnosed`.

*Use case:* UC-COR-02, UC-COR-04 · *Screens:* DLG-COR-01, SCR-COR-01

## Part 5 · Sign off
In one step you close the issues that were merged and verified.

### Step 15 · Sign off the verified issues

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue — BuildItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Queue").font(.title2); Spacer(); Text("Verified, waiting for your sign-off").font(.caption).foregroundStyle(.secondary) }
    HStack(spacing: 8) {
      IDChip(id: "F-12"); Text("Call times per department").font(.headline)
      Text("5 issues · 5 verified").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Close verified as completed…").buttonStyle(.borderedProminent).callout(2, alignment: .top)
    }
    List {
      Row("#41 Add call-time grid", subtitle: "verified · merged · tree 7c1e90a", detail: "Close as completed").selected().callout(1)
      Row("#42 Departments without a call time", subtitle: "verified · merged", detail: "Close as completed")
      Row("#43 Call-time rounding rule", subtitle: "verified · merged", detail: "Close as completed")
      Row("#44 Export the call sheet to PDF", subtitle: "verified · merged", detail: "Close as completed")
      Row("#58 Camera call time blank after reopen", subtitle: "bug · verified · regression item passed", detail: "Close as completed")
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    HStack { IDChip(id: "#41"); Pill(text: "verified", tint: "#2f9e44") }
    Text("Reviewed at tree 7c1e90a by ben (Developer) · merged by sdd-verify").font(.caption)
    Text("Closing records: completed, by human:ben").font(.caption).foregroundStyle(.secondary)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

1. Select **#41** (#1) and read the inspector: reviewed tree, merged by sdd-verify. Do the same for the others.
2. Click **Close verified as completed…** (#2), or **Close as completed** on a single row.

**Why:** Verified means merged and checked; closing it as completed is your sign-off that the work item is done. The fix for #58 is closed once QA's regression item passes.

**What happens:** Each issue is closed with the reason completed, recorded as `human:ben`. The work item F-12 leaves the Queue, and the issues remain in trace as closed.

**Without the app:** `sio issues close 41 --reason completed --actor human:ben` for each verified issue.

*Use case:* UC-IMPL-14 · *Screens:* SCR-IMPL-01, SCR-IMPL-02, DLG-CMN-03

## Usability review
| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 2 | The design shows the inbox only in SpecItOut's window (SCR-SHELL-06), with the actions of that app. How the BuildItOut variant reads for rows owned by SpecItOut is implied, not drawn. | Minor | Draw the inbox in BuildItOut with an 'Open in SpecItOut' row. | Open — design gap |
| 3, 7 | The queue-analyst's statement of open questions is the only thing that unlocks **Accept batch**; if it is wrong, the developer cannot tell. | Minor | Show how many of the batch's issues cite a requirement and flag any that do not. | Open — design gap |
| 6 | Two things share the amber dot: an agent waiting at a prompt (UC-SESS-03) and a parked question that has already finished the session (UC-IMPL-03 6a). It is unclear which one the dot in the dock means once the entry has failed. | Major | Say in the dot's tooltip whether the session is still open; on a parked question, the dock tab should read 'Question parked on #43, answer in the sheet'. | Open — design gap |
| 7 | After **Send answer** three more actions are needed (**Review next**, plan again, **Start queue**) before the issue runs. | Major | Offer one 'Answer and continue' that chains issue review and planning. | Open — design gap |
| 8 | **Ledger row for R-CAL-006: missing** is shown but the issue offers no action to fix it. | Minor | Link the row to the Ledger view (SCR-IMPL-04, still a stub). | Open — design gap |
| 10 | The diff viewer (SCR-REV-03) is a stub: the mockup here follows its element table, not a drawn design. | Minor | Draw SCR-REV-03 with the range selector and read mark. | Open — design gap |
| 12 | The generic gate sheet (DLG-GATE-01) is drawn for a Define gate; the review variant here is derived from UC-REV-06. | Minor | Draw the Review variant with tree hash and nodes read. | Open — design gap |
| 15 | No use case or screen covers sign-off: ST-3 T3 and FL-IMPL-01 say the developer closes verified issues as completed, but no control is designed. | Major | Add a use case and a **Close as completed** action on SCR-IMPL-01 and SCR-IMPL-02, with a bulk form per work item. | Fixed — UC-IMPL-14 added |
| 1–15 | The design's example batch uses issue numbers #40, #57, #58, while the bug #58 here is a different issue; a reader moving between pages may confuse them. | Minor | Align the example numbers across implement.md and correct.md. | Open — design gap |

## Screens that worked well
- **Queue by work item (SCR-IMPL-01):** the **Next** strip and the per-row action buttons mean you never have to work out what to do from labels.
- **Answer clarification (DLG-IMPL-02):** the question, its cited requirements and the answer field sit side by side, and the sheet says in whose name the answer will be recorded.
- **Review: change map (SCR-REV-01):** grouping by requirement, with untraced changes kept apart, lets you review a work item once instead of issue by issue.
- **Gate decision (DLG-GATE-01):** the same sheet for every gate, with evidence first and consequences listed, makes the approval feel the same everywhere.
