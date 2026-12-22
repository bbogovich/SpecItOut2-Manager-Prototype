---
title: "Product Owner: from a feature idea to an accepted release"
---
# Tutorial: Product Owner — from a feature idea to an accepted release

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-PO · **Journey:** JR-PO · **Apps:** SpecItOut (with hand-offs to MockItOut and BuildItOut, shown but not walked)

## What you will do

You are the Product Owner of **CallSheet**, an app that production coordinators use to publish call sheets for a shoot. A stakeholder has asked for call times that differ by department. You will take that idea all the way: file it as feature **F-12 "Call times per department"**, let an agent draft it, answer its questions, decide the Define gate, follow the feature as design and specification pick it up, ask for a change to it, try the finished build and accept it, then prepare a release and record go.

By the end:

- F-12 is defined, designed, built and accepted, and you decided each gate yourself in a gate sheet, with the evidence in front of you;
- a change request (F-12.CR-2) is filed against the approved wording and waits in your inbox;
- release 1.3.0 is recorded with its notes and its tag, and nothing is left unseen in your Inbox.

You do this in 16 steps, in five parts. They are spread over several days: you work in short sittings, and the agents and the other roles do their parts in between.

## You need

| Item | Detail |
|---|---|
| Apps | SpecItOut. MockItOut and BuildItOut are used by the designer and developers; you only follow a deep link to them (steps 7 and 12). If they are not installed, the item opens read-only in SpecItOut with the terminal command that does the work. |
| Projects | The workspace holds **CallSheet** (definition 0.4.0 and design 0.3.1, in the same product), **CallSheet-Spec** (specification 1.2.0) and **CallSheet-macOS** (implementation). Each project's `.claude/settings.json` enables the `specitout` plugin and not `vibeitout`; the first agent session in each checks this (DLG-SESS-01). |
| Role | Product Owner of CallSheet. You hold one role, so the toolbar shows **Acting as Product Owner** as plain text, without a menu (UC-NAV-01). Your alias is `ana`; decisions are recorded as `human:ana`. |
| Time | About 40 minutes of your own attention in total. Each decision takes one sheet and under five minutes with the evidence open. |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · File the feature and get it ready to decide

In four steps you open the Inbox, file F-12 from a short brief, watch an agent draft it and answer the questions it parked.

### Step 1 · Open SpecItOut on the Inbox

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "Inbox", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 10) {
    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("0 decisions").font(.callout).foregroundStyle(.secondary).callout(1); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }
    ContentUnavailableView("Nothing waits on you as Product Owner", systemImage: "tray")
    Text("Now working: Implementer on #41 in CallSheet-macOS. Next gate: review of #41 (Developer).").font(.caption).foregroundStyle(.secondary).padding(6).border(.separator).cornerRadius(6)
    HStack { Text("Have an idea for the product?").font(.callout); Button("Capture a feature…", systemImage: "plus").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Select an item").font(.headline); Text("0 decisions waiting").font(.caption).foregroundStyle(.secondary) }.padding(10).frame(width: 260)
} terminal: { AgentDock(tabs: ["Implementer · #41", "Terminal"]) }
```

1. Open SpecItOut. It opens on **Inbox**, the home view, and the sidebar badge and the header (#1) both say that nothing waits on you.
2. Choose **Capture a feature…** (#2), the empty state's suggestion. In the Define view the same sheet opens with **New feature…** (⌘N).

**Why:** the Inbox is where every app starts, so you never have to hunt for what needs a decision. When it is empty it shows what the agents are doing and the next gates they will reach, so you know when to come back.

**What happens:** the **New feature** sheet opens over the window. Your role is plain text in the toolbar because you hold one role; with several, **Acting as** would filter the Inbox and set your default view.

**Without the app:** `sio issues list --label ready` in each project lists what waits for a decision.

*Use case:* UC-NAV-02, UC-NAV-01, UC-DEF-01 · *Screens:* SCR-SHELL-01, SCR-SHELL-06, SCR-SHELL-04

### Step 2 · File F-12 from a short brief

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "New feature", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("New feature").font(.title3)
  Text("CallSheet ▸ Definition 0.4.0").font(.caption).foregroundStyle(.secondary)
  Form {
    TextField("Title", text: "Call times per department").callout(1)
    TextEditor(text: "Crews start at different times, but a sheet shows one call time. Let the coordinator set a call time for each department, so the camera crew and the catering crew each read their own.").frame(height: 110).callout(2)
    Picker("Priority", selection: "High") { Text("High"); Text("Medium"); Text("Low") }.callout(3)
    Picker("Personas", selection: "Production coordinator") { Text("Production coordinator"); Text("Crew member") }
  }
  Text("An agent drafts criteria, use cases and personas from the brief. Nothing is approved until you decide it.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("File feature  ⌘↩").buttonStyle(.borderedProminent).callout(4, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. Check the **Title** (#1). It is suggested from the first sentence of the brief; here you shorten it to "Call times per department".
2. Write the **Brief** (#2) in plain words, as you would tell a colleague. It is kept verbatim as the origin of the feature.
3. Set **Priority** to High (#3). Leave **Personas** on Production coordinator, or pick another the product already has.
4. Press **File feature** (#4), or ⌘↩.

**Why:** you describe the need; you do not write criteria or use cases. The agent drafts those, and you decide the result later.

**What happens:** the sheet closes. A definition issue of type feature is filed at `triage` with your brief quoted verbatim, attributed to `human:ana`. If the title matches an existing feature, the sheet names it and offers **Change request…** instead; if the command fails, the sheet stays open with the error and **Retry**, and your text is kept.

**Without the app:** `sio issues create --type feature --title "Call times per department" --body-file brief.md --priority high --actor human:ana`

*Use case:* UC-DEF-01 · *Screens:* DLG-DEF-01, SCR-DEF-01

### Step 3 · Watch the agent draft it in the dock

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature board — SpecItOut", device: .desktop, chrome: "macos")

struct BoardCard: View {
  var id: String
  var title: String
  var pills: [String] = []
  var tint: String = "#868e96"
  var body: some View {
    VStack(alignment: .leading, spacing: 4) {
      HStack(spacing: 4) { IDChip(id: id) }
      Text(title).font(.caption)
      HStack(spacing: 3) { ForEach(pills) { p in Pill(text: p, tint: tint) } }
    }
    .padding(6).border(.separator).cornerRadius(6).frame(maxWidth: .infinity, alignment: .leading)
  }
}

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.4.0", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("Features").font(.title2); Spacer(); Button("New feature…  ⌘N", systemImage: "plus").buttonStyle(.borderedProminent) }
    HStack(alignment: .top, spacing: 6) {
      VStack(alignment: .leading, spacing: 6) { Text("New · 1").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-12", title: "Call times per department", pills: ["drafting"]).callout(1) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Defined · 1").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-13", title: "Weather on the sheet", pills: ["on hold"]) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Designing · 0").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Specifying · 0").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Implementing · 2").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-9", title: "Shoot day calendar") }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Accepted · 2").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-8", title: "Cast and crew roster") }.frame(maxWidth: .infinity, alignment: .topLeading)
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-12 is here").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "drafting", tint: "#868e96") }
    Text("New: issue #47 at triage").font(.caption)
    Text("Next: the reviewer's pass, then ready").font(.caption).foregroundStyle(.secondary)
    Button("Open feature")
  }.padding(10).frame(width: 240)
} terminal: {
  AgentDock(tabs: ["Definition author · F-12", "Terminal"], lines: ["⏺ sdd-define F-12  drafting criteria", "⏺ sio change record 47 --kind additive --summary \"Call times per department\"", "  waiting for definition-reviewer"]).callout(2)
}
```

1. Find the new card **F-12** in the **New** column (#1). Its pill says **drafting**.
2. Open the dock if it is closed (⌃`) and select the tab **Definition author · F-12** (#2). The skill `sdd-define` is running in the agent's own terminal; you can read it, and type in it if it ever asks.

**Why:** agent work happens in the open (PAT-2). You can see what the agent does and what it costs, and you never have to wait on a silent process.

**What happens:** the agent drafts criteria, goal-level use cases and personas on a working branch of the definition. The definition-reviewer agent then adds its findings as a comment. When both are done the agent labels the issue `ready` and the Inbox gains **Review feature F-12**. If the folder is not yet trusted, the dock says that the session is waiting for you to answer Claude's trust question in the terminal; the app never types into it for you.

**Without the app:** run the skill `sdd-define` in a Claude session in the definition project; `sio issues list --label ready --type feature` shows when it is waiting.

*Use case:* UC-DEF-01 · *Screens:* SCR-DEF-01, SCR-SESS-01

### Step 4 · Answer the reviewer's clarification markers

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature detail — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.4.0", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Features ▸").font(.caption).foregroundStyle(.secondary)
      IDChip(id: "F-12"); Text("Call times per department").font(.title3)
      Pill(text: "New", tint: "#868e96"); Pill(text: "needs-clarification", tint: "#f08c00"); Pill(text: "1 question", tint: "#e03131")
      Spacer()
      Button("Approve…").buttonStyle(.borderedProminent).disabled(true)
    }
    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("Acceptance criteria").font(.headline)
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC1"); Text("A coordinator sets a call time for each department of a shoot day.").font(.callout); Pill(text: "new", tint: "#2f9e44") }
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC2"); Text("A department without a call time shows the sheet's default.").font(.callout); Pill(text: "new", tint: "#2f9e44") }
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC3"); Text("A department's call time applies to its crew on night shoots too.").font(.callout); Pill(text: "new", tint: "#2f9e44") }
        Text("Use cases").font(.headline)
        Text("UC-1  Set a call time for a department").font(.callout)
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Clarification markers").font(.headline)
        VStack(alignment: .leading, spacing: 4) {
          Text("[?] Does a department's time apply on night shoots too? (F-12.AC3)").font(.callout)
          Text("Options: yes · no, nights keep the sheet's time").font(.caption).foregroundStyle(.secondary)
          TextField("Your answer", text: "Yes. Nights are where the sheet goes wrong today.").callout(1)
          Button("Save answer").callout(2, alignment: .top)
        }.padding(8).border("#f08c00").cornerRadius(6)
      }.frame(width: 300)
    }
    Text("Comments · 2").font(.headline)
    Text("definition-reviewer: AC3 and the sheet default in AC2 can disagree; confirm which wins.").font(.caption).foregroundStyle(.secondary)
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("F-12").font(.headline); Text("New feature, ready for review").font(.caption); Divider(); Text("Approval will make suspect").font(.caption).foregroundStyle(.secondary); Text("Nothing yet: F-12 is new.").font(.caption) }.padding(10).frame(width: 240)
} terminal: {
  AgentDock(tabs: ["Definition author · F-12", "Terminal"], lines: ["⏺ [?] marker 1 waits for the product owner", "⏺ sio issues label 47 --set needs-clarification"]).callout(3)
}
```

1. Select the Inbox row **Answer question on F-12**. Feature detail opens at the first marker, with the agent's question, its options and the clause it concerns. Type your answer, or pick one of the options (#1).
2. Press **Save answer** (#2). It is saved as a comment by `ana` as Product Owner.
3. Watch the dock (#3): when the last marker is answered the agent starts again on the same issue and redrafts.

**Why:** the draft cannot be approved while a question is open, so the agent stops and asks instead of guessing. **Approve…** stays disabled and says "1 question unanswered" until you answer.

**What happens:** the issue is labelled `feedback-provided`, the Inbox row leaves, the agent removes the marker and returns the item to `ready`. The row comes back as **Review feature F-12**, marked "revised". Switch the clause list to **Changes** to read it against the earlier draft. To push back on a clause rather than answer, select it and choose **Comment…**; the composer lets you send it as **Feedback to agent** (the agent redrafts) or as a **Comment** for people.

**Without the app:** `sio issues comments N` shows the question; `sio issues comment N --body "Yes, nights too."`, then `sio issues label N --set feedback-provided`.

*Use case:* UC-DEF-15, UC-DEF-03 · *Screens:* SCR-DEF-02, SCR-SHELL-06, DLG-CMN-02, SCR-SESS-01

## Part 2 · Decide the Define gate and watch the hand-off

In four steps you approve F-12 with its evidence, see it applied and handed off, follow a design question to MockItOut, and approve the design when the architect has marked it feasible.

### Step 5 · Approve F-12 in the gate sheet

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Define gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer() }
  Text("Written by agent definition-author · reviewed by definition-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Diff against 0.4.0: 1 feature added, 4 acceptance criteria").font(.caption)
    Text("Review report: 4 checks passed, 0 findings; 1 question answered").font(.caption)
    Text("Bound to hash 3e07e97d44d5").font(.caption).foregroundStyle(.secondary)
    Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus").callout(1, alignment: .top)
  }.padding(8).border(.separator).cornerRadius(6)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· make F-12 defined; design issues will be filed for 3 user-interface items").font(.caption).callout(2)
    Text("· move the definition from 0.4.0 to 0.5.0 when released").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Text("Product Owner").font(.caption) }
  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 48)
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. Select the Inbox row **Review feature F-12** and press **Decide…** (⌘↩), or press **Approve…** (⌘↩) in the feature detail. Read the **Evidence** first; **Open diff** (#1, ⌘D) shows the full diff against the approved definition. Tab walks the evidence.
2. Read what approving will change (#2): F-12 becomes defined, design issues will be filed, and the definition version will move.
3. Press **Approve** (#3), or ⌘↩.

**Why:** the Define gate is yours alone; an agent can never set `approved`. The approval is bound to the hash shown, so it applies to exactly what you read. If the draft changed meanwhile, the sheet reloads the evidence and you decide again.

**What happens:** the sheet records the decision as `human:ana` as Product Owner, with the time and the hash, and closes. **Request changes** needs a comment and sends the draft back; **Reject** needs a reason and closes the issue as not planned. A decision is never undone, only reversed by a new decision.

**Without the app:** `sio issues label N --set approved --actor human:ana`

*Use case:* UC-DEF-04, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-DEF-02, SCR-SHELL-06

### Step 6 · See F-12 applied and handed off

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature board — SpecItOut", device: .desktop, chrome: "macos")

struct BoardCard: View {
  var id: String
  var title: String
  var pills: [String] = []
  var tint: String = "#868e96"
  var body: some View {
    VStack(alignment: .leading, spacing: 4) {
      HStack(spacing: 4) { IDChip(id: id) }
      Text(title).font(.caption)
      HStack(spacing: 3) { ForEach(pills) { p in Pill(text: p, tint: tint) } }
    }
    .padding(6).border(.separator).cornerRadius(6).frame(maxWidth: .infinity, alignment: .leading)
  }
}

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.5.0", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("Features").font(.title2); Spacer(); Button("New feature…  ⌘N", systemImage: "plus") }
    HStack(alignment: .top, spacing: 6) {
      VStack(alignment: .leading, spacing: 6) { Text("New · 0").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Defined · 1").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-13", title: "Weather on the sheet", pills: ["on hold"]) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Designing · 1").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-12", title: "Call times per department").callout(2) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Specifying · 0").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Implementing · 2").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-9", title: "Shoot day calendar") }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Accepted · 2").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-8", title: "Cast and crew roster") }.frame(maxWidth: .infinity, alignment: .topLeading)
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-12 is here").font(.headline)
    HStack { IDChip(id: "F-12"); IDChip(id: "#61"); IDChip(id: "#62"); IDChip(id: "#63") }
    Text("Designing: 3 design issues filed at triage, stamped 0.5.0").font(.caption).callout(3)
    Text("Next: the designer designs; you decide the design gate").font(.caption).foregroundStyle(.secondary)
    Button("Open feature")
  }.padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Definition author · F-12", "Terminal"], lines: ["⏺ sio issues enqueue --action apply 47", "⏺ sio change apply 47 --bump minor --summary \"Call times per department\"", "  definition 0.4.0 → 0.5.0 · issue 47 applied", "⏺ sio handoff --to ../CallSheet-Spec --tier definition --file", "  filed 3 design issues (#61 #62 #63)"]).callout(1)
}
```

1. Watch the dock (#1). The apply entry runs the change set, the definition version moves, the issue is labelled `applied` and then closed, and the hand-off files one design issue for each changed user-interface item.
2. Look at the board. F-12 has left **New** and sits in **Designing** (#2).
3. Select the card; the **Why F-12 is here** inspector (#3) names the issues behind its column and what moves it next.

**Why:** the card moved because the work moved. You did not drag anything, and you cannot: status is derived from labels, queue entries and commits.

**What happens:** the definition shows 0.5.0 in the sidebar, and three design issues (#61 to #63) wait in MockItOut's inbox for the designer. If the apply fails on a merge conflict, the issue stays `approved`, the agent's tab shows the failure and your Inbox shows **Apply failed** with the log. If the hand-off would write to a project that is not in the workspace, the app shows the dry run and the project to add; nothing is filed.

**Without the app:** `sio issues enqueue --action apply N`, then the skill `sdd-apply` (or `sio change apply N --bump minor --summary "…"`), then `sio handoff --to ../CallSheet-Spec --tier definition` as a dry run and again with `--file`.

*Use case:* UC-DEF-04, UC-DEF-13 · *Screens:* SCR-DEF-01, SCR-SESS-01

### Step 7 · Follow a design question to MockItOut

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("1 decision").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }
    List {
      Section("CallSheet design") {
        Row("Answer · #61 Does a night-shoot sheet show two call times?", subtitle: "design · needs-clarification · waiting 3 h", detail: "MockItOut").selected().callout(1)
      }
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "#61"); IDChip(id: "F-12"); Pill(text: "needs-clarification", tint: "#f08c00") }
    Text("The designer asks: when a department starts at night, does the sheet show the department's time, the sheet's time, or both?").font(.caption)
    Text("This decision belongs to MockItOut.").font(.caption).foregroundStyle(.secondary)
    Button("Open in MockItOut  ⌥⌘O").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }.padding(10).frame(width: 300)
} terminal: { AgentDock(tabs: ["Terminal"], lines: ["⏺ specitout://open?project=CallSheet&id=61", "  → opens in mockitout://"]) }
```

1. When the designer parks a question for you, a row appears in your Inbox. It names the owning app on its right (#1), here **MockItOut**. Selecting it shows the evidence in the inspector without leaving SpecItOut.
2. Choose **Open in MockItOut** (#2, ⌥⌘O). MockItOut opens on issue #61, with the same workspace and the same Inbox. You answer there, and ⌘[ in MockItOut or the Dock brings you back to SpecItOut where you left off. This tutorial does not walk through MockItOut; the designer's own tutorial does.

**Why:** a decision is taken in the app that owns it (UXD-4), but you only ever have one Inbox to watch. The row tells you where the work is and why, so you never have to learn the other apps' navigation.

**What happens:** the deep link carries the workspace, project, item and your acting role. If MockItOut is not installed, the item opens in SpecItOut read-only, with the terminal command that does the work and a link to install the app. Nothing is recorded by the hand-off itself.

**Without the app:** open the design project in a terminal and run the design stage's skill from the plugin; deep links look like `mockitout://open?project=CallSheet&id=61`.

*Use case:* UC-NAV-11, UC-NAV-02 · *Screens:* SCR-SHELL-06, SCR-SHELL-04

### Step 8 · Approve the design from your Inbox

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Design gate").font(.title3); IDChip(id: "#61"); Text("Call time per department on the sheet").font(.headline); Spacer() }
  Text("Designed by designer ben in MockItOut · reviewed by design-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Comparison: sheet screen before and after, 3 changed elements").font(.caption).callout(1)
    Text("Architect verdict: feasible, no new dependency").font(.caption).callout(2)
    Text("Review report: 5 checks passed, 0 findings").font(.caption)
    Text("Bound to hash 9a21c0be1f74").font(.caption).foregroundStyle(.secondary)
  }.padding(8).border(.separator).cornerRadius(6)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· apply the design change and move the design from 0.3.1 to 0.4.0").font(.caption)
    Text("· queue the specification of F-12 for the architect's batches").font(.caption)
  }
  TextEditor(text: "Comment (required to send back or reject)").frame(height: 48)
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Send back  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. Open the Inbox row **Approve design** and press **Decide…**. Compare the design before and after in the evidence (#1).
2. Read the architect's verdict (#2). If it is missing, the sheet says "Waiting for the architect's verdict" and does not offer **Approve**.
3. Press **Approve** (#3) or choose **Send back** with a reason.

**Why:** the designer designs and the architect says whether it can be built, but whether it is what you want is your call. Approval comes to you in SpecItOut even though the design was made in MockItOut: you do not need to open the designer's app to decide.

**What happens:** the issue is `approved` as `human:ana`, the design change is applied and the design version moves. The architect's work on the specification begins.

**Without the app:** `sio issues label <id> --set approved` from the gate, then `sio change apply <n> --bump minor --summary "…"`.

*Use case:* UC-DES-09, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-SHELL-06

## Part 3 · Follow the work and ask for a change

In two steps you watch F-12 move across the board and file a change request on its approved wording.

### Step 9 · Watch F-12 move across the board

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature board — SpecItOut", device: .desktop, chrome: "macos")

struct BoardCard: View {
  var id: String
  var title: String
  var pills: [String] = []
  var tint: String = "#868e96"
  var body: some View {
    VStack(alignment: .leading, spacing: 4) {
      HStack(spacing: 4) { IDChip(id: id) }
      Text(title).font(.caption)
      HStack(spacing: 3) { ForEach(pills) { p in Pill(text: p, tint: tint) } }
    }
    .padding(6).border(.separator).cornerRadius(6).frame(maxWidth: .infinity, alignment: .leading)
  }
}

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.5.0", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) { Text("Features").font(.title2); Spacer(); SearchField("Filter by ID or title"); Button("New feature…  ⌘N", systemImage: "plus") }
    HStack(alignment: .top, spacing: 6) {
      VStack(alignment: .leading, spacing: 6) { Text("New · 0").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Defined · 1").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-13", title: "Weather on the sheet", pills: ["on hold"]) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Designing · 0").font(.caption).foregroundStyle(.secondary) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Specifying · 1").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-12", title: "Call times per department", pills: ["architect review"], tint: "#7048e8").callout(1) }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Implementing · 2").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-9", title: "Shoot day calendar", pills: ["2 bugs"], tint: "#e03131") }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) { Text("Accepted · 2").font(.caption).foregroundStyle(.secondary); BoardCard(id: "F-8", title: "Cast and crew roster", pills: ["accepted"], tint: "#2f9e44") }.frame(maxWidth: .infinity, alignment: .topLeading)
    }
    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).callout(2)
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-12 is here").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "architect review", tint: "#7048e8") }
    Text("Specifying: design approved at 0.4.0; the architect is making the specification ready").font(.caption)
    Text("Next: specification change set approved, then implementation").font(.caption).foregroundStyle(.secondary)
    Button("Open feature").buttonStyle(.borderedProminent).callout(3, alignment: .top)
  }.padding(10).frame(width: 260)
} terminal: { AgentDock(tabs: ["Terminal"], lines: ["⏺ nothing running for F-12 · waiting on the architect"]) }
```

1. Look at **F-12** (#1). When the design was approved it moved from **Designing** to **Specifying**; the pill **architect review** shows that a person is on it. Later it moves to **Implementing and testing**, then to **Accepted and delivered**, without you doing anything.
2. If you try to drag a card to another column, it springs back and the notice (#2) appears again: there is no other way to set a stage.
3. Select the card to read **Why F-12 is here**, then press **Open feature** (#3) or Return for the feature detail.

**Why:** a board that you could drag would drift from the truth. This one only reports it, and each card tells you which label, queue entry or commit put it there and what blocks it.

**What happens:** a card changes within five seconds of its issue changing in any app of the suite. The overlays **blocked**, **suspect**, **on hold**, **architect review** and the bug count are text, not colour alone. Filters narrow the cards without changing any state.

**Without the app:** there is no single command. The status is derived from issue labels, queue entries and git, which the app composes from `sio issues list` (UXQ-1).

*Use case:* UC-DEF-13 · *Screens:* SCR-DEF-01, SCR-SHELL-04

### Step 10 · File a change request on the approved feature

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "New change request", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("New change request").font(.title3); Spacer(); IDChip(id: "F-12") }
  Text("Call times per department · defined at 0.5.0").font(.caption).foregroundStyle(.secondary)
  SegmentedControl(items: ["Additive", "Revision"], selected: "Revision").callout(1)
  Text("Supersedes").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Checkbox("F-12.AC1  A coordinator sets a call time for each department of a shoot day.", isOn: false)
    Checkbox("F-12.AC2  A department without a call time shows the sheet's default.", isOn: true).callout(2)
    Checkbox("F-12.AC3  A department's call time applies to its crew on night shoots too.", isOn: false)
  }
  Form {
    TextField("Summary", text: "A department without a call time shows nothing").callout(3)
    TextEditor(text: "A default that differs from the department's own time confuses crews; an empty cell is clearer.").frame(height: 60)
    Picker("Priority", selection: "Medium") { Text("High"); Text("Medium") }
  }
  Text("A revision must name what it supersedes.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("File change request  ⌘↩").buttonStyle(.borderedProminent).callout(4, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. In F-12's feature detail choose **Change request…** (in the breadcrumb, the **Item** menu, or the card's context menu). Set **Kind** to **Revision** (#1); choose **Additive** if you only add criteria.
2. Tick the criterion it replaces under **Supersedes** (#2). A revision needs at least one.
3. Write the **Summary** (#3) and **Why**. Why gives the reason, not the wording.
4. Press **File change request** (#4).

**Why:** approved wording changes only by a change request, so every edit has a reason, an owner and a trail. A criterion that another open change request already supersedes shows a warning that names it.

**What happens:** a change-request issue **F-12.CR-2** is filed at `triage`, citing F-12 and F-12.AC2. The board shows it in **New** with the pill **drafting**. The definition-author agent drafts the wording and the reviewer adds findings; when both are done it appears in your Inbox. Deciding it later (UC-DEF-07) shows what approval would make suspect, for example screens and requirements that cite F-12.AC2. Because F-12 already has work in flight, the sheet notes that the request is its own work item and its batches depend on the base's.

**Without the app:** `sio issues create --type change-request …` in the definition project; `sio-docs suspects` shows what a change would make suspect.

*Use case:* UC-DEF-05, UC-DEF-07 · *Screens:* DLG-DEF-02, SCR-DEF-02, SCR-DEF-01

## Part 4 · Try the build and accept the work item

In three steps you open the acceptance items, try the build and record results, and accept F-12.

### Step 11 · Open the acceptance items

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Acceptance items — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Accept F-12 · Call times per department").font(.title2)
      Pill(text: "1 of 5 passed", tint: "#f08c00")
      Spacer()
      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true)
    }
    List {
      Row("TC-A1  Set a call time for a department", subtitle: "F-12.AC1", detail: "passed")
      Row("TC-A2  A department without a time shows the default", subtitle: "F-12.AC2", detail: "open").selected().callout(1)
      Row("TC-A3  Copy a call time to the next day", subtitle: "F-12.AC3", detail: "open")
      Row("TC-A4  Night shoots keep the department's time", subtitle: "F-12.AC4", detail: "open")
      Row("TC-A5  Print the sheet with department times", subtitle: "F-12.AC5", detail: "open")
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("TC-A2 A department without a time shows the default").font(.headline).callout(2)
    HStack { IDChip(id: "F-12.AC2") }
    Text("1. Open the Grip department with no call time. 2. Read the sheet.").font(.caption)
    Text("Expected: the Grip row shows the sheet's call time.").font(.caption)
    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }
    Button("Open build and run").buttonStyle(.borderedProminent)
  }.padding(10).frame(width: 300)
} terminal: { AgentDock(tabs: ["Terminal"], lines: ["⏺ sio items status --work-item F-12", "  1 of 5 passed · 0 failed · 4 open"]) }
```

1. When the developers have implemented and verified F-12, the Inbox row **Try F-12: 5 acceptance items** appears. Select it and press Return, or choose **Accept** in the card's context menu. The acceptance list opens (#1).
2. Select an item. The right pane (#2) shows its steps, the expected result and the criterion it comes from.

**Why:** you accept the feature against the criteria you approved, not against a developer's say-so. The planner filed one acceptance item for each criterion.

**What happens:** **Accept work item…** stays disabled, with the open items listed on hover, until every item is passed or waived and no linked bug is open. Each row reads as, for example, "Test case A2, criterion AC2, open".

**Without the app:** `sio items status --work-item F-12`

*Use case:* UC-DEL-08 · *Screens:* SCR-DEL-01

### Step 12 · Try the build and record each result

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Acceptance items — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Accept F-12 · Call times per department").font(.title2)
      Pill(text: "4 of 5 passed", tint: "#f08c00")
      Spacer()
      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true)
    }
    List {
      Row("TC-A1  Set a call time for a department", subtitle: "F-12.AC1", detail: "passed")
      Row("TC-A2  A department without a time shows the default", subtitle: "F-12.AC2", detail: "passed")
      Row("TC-A3  Copy a call time to the next day", subtitle: "F-12.AC3", detail: "passed")
      Row("TC-A4  Night shoots keep the department's time", subtitle: "F-12.AC4", detail: "open").selected()
      Row("TC-A5  Print the sheet with department times", subtitle: "F-12.AC5", detail: "waived: ana")
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("TC-A4 Night shoots keep the department's time").font(.headline)
    HStack { IDChip(id: "F-12.AC4") }
    Text("1. Set Camera to 05:30 and the sheet to 07:00. 2. Mark the day a night shoot. 3. Read the sheet.").font(.caption)
    Text("Expected: Camera still reads 05:30.").font(.caption)
    HStack { Button("Pass  1").callout(2, alignment: .top); Button("Fail  2"); Button("Waive…  3") }
    Button("Open build and run", systemImage: "hammer").buttonStyle(.borderedProminent).callout(1, alignment: .top)
  }.padding(10).frame(width: 300)
} terminal: { AgentDock(tabs: ["Terminal"], lines: ["⏺ builditout://open?project=CallSheet-macOS&id=F-12.TC-A4", "  → opens the run view with the steps beside the build"]) }
```

1. Select **TC-A4** and choose **Open build and run** (#1). BuildItOut opens on the item's run view, with the steps beside the running build. This tutorial does not walk through BuildItOut. You follow the steps there, then come back with ⌘[ or the Dock.
2. Choose **Pass** (#2), or press 1. Choose **Fail** (2) to describe what you saw: the app files a bug linked to the item. Choose **Waive…** (3) to give a reason. Here you have already waived TC-A5, because the printing path is covered by F-14's own acceptance.

**Why:** you try the real feature, but the build and run view belongs to the developers' app, because that is where the build lives (UXQ-3). Only the verdict comes back to you.

**What happens:** the item shows its new state and the pill counts it, here **4 of 5 passed**; with one waived, every item is resolved and **Accept work item…** becomes available. Each result is recorded as `human:ana` with what you observed. A waiver shows its reason wherever the work item is shown. If BuildItOut is not installed, the steps are shown with the terminal commands that build and run the product, and you record the result here.

**Without the app:** `sio items result ITEM --outcome pass --observed "…"`; `--outcome fail --observed "…" --bug` for a failure; `--outcome skip --observed "reason"` for a waiver.

*Use case:* UC-DEL-08, UC-NAV-11 · *Screens:* SCR-DEL-01, SCR-TEST-02

### Step 13 · Accept the work item

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Acceptance gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer() }
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Acceptance items: 4 passed, 1 waived (TC-A5, ana: covered by F-14)").font(.caption).callout(1)
    Text("Verification items: 12 of 12 passed").font(.caption)
    Text("Linked bugs: none open").font(.caption)
  }.padding(8).border(.separator).cornerRadius(6)
  VStack(alignment: .leading, spacing: 3) {
    Text("Accepting will").font(.subheadline)
    Text("· mark F-12 accepted").font(.caption).callout(2)
    Text("· offer F-12 to the next release candidate").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Text("Product Owner").font(.caption) }
  HStack { Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Accept  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Press **Accept work item…** (⌘↩) in the acceptance list, or **Decide…** on the Inbox row **Accept F-12**. Read the acceptance items with their results and waiver reasons, the verification items and any linked bugs (#1).
2. Read what accepting will do (#2).
3. Press **Accept** (#3).

**Why:** this is the Accept gate and only a Product Owner decides it. If an item is open or failed, **Accept** is disabled and the sheet lists what is left. **Request changes** returns you to the list with a comment.

**What happens:** the acceptance is recorded with you, your role and the result summary. The F-12 card moves to **Accepted and delivered** by derivation, and F-12 is offered to the next release candidate.

**Without the app:** `sio items accept --work-item F-12 --actor human:ana`

*Use case:* UC-DEL-09, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-DEL-01

## Part 5 · Prepare the release and record go

In three steps you assemble release 1.3.0, read its readiness report and record the decision.

### Step 14 · Prepare the release candidate and its notes

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Release — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Release candidate 1.3.0").font(.title2)
      Pill(text: "candidate", tint: "#868e96")
      Text("since v1.2.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("New release candidate").callout(1, alignment: .top)
      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true)
    }
    SegmentedControl(items: ["Readiness", "Notes", "History"], selected: "Notes").callout(2)
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("Release notes (draft)").font(.headline)
        Text("Added: call times per department (F-12), location notes (F-7), cast and crew roster (F-8). Fixed: sheet totals after a day is removed (#52).").font(.callout)
        Text("Drafted by release-scribe from 4 accepted work items and 1 fix.").font(.caption).foregroundStyle(.secondary)
        Button("Edit notes").callout(3, alignment: .top)
      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6)
      VStack(alignment: .leading, spacing: 4) {
        Text("Preview").font(.headline)
        Text("1.3.0").font(.title3)
        Text("Added: call times per department, location notes, cast and crew roster.").font(.caption)
        Text("Fixed: sheet totals after a day is removed.").font(.caption)
      }.frame(width: 320, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6)
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Candidate 1.3.0").font(.headline); Text("Version proposed from the change kinds: minor, for features.").font(.caption); Text("Included: F-7, F-8, F-9, F-12 and fixes #52, #55.").font(.caption) }.padding(10).frame(width: 240)
} terminal: { AgentDock(tabs: ["Release scribe · 1.3.0", "Terminal"], lines: ["⏺ sio release check --since v1.2.0", "⏺ drafting releases/draft-v1.3.0.md"]) }
```

1. In the **Release** view (⌘3) choose **New release candidate** (#1). The dialog proposes 1.3.0, a minor version, from the change kinds, and lists the accepted work items and the fixes closed since the last tag; untick any you want to leave out.
2. When the candidate exists, select the **Notes** tab (#2). The release-scribe agent has drafted notes grouped by work item with the criteria each satisfies.
3. Press **Edit notes** (#3) to change the wording, or comment to ask the agent for a rewrite. The preview shows the notes as the release will record them.

**Why:** the notes are written for the people who read the release, so you check them before anything is recorded; the agent does the first draft from what was accepted.

**What happens:** the notes are saved as the candidate's notes file in the working tree. Nothing is released yet and no tag exists.

**Without the app:** the skill `sdd-deliver` with the release-scribe agent; edit `releases/draft-v1.3.0.md`; `sio release check --since v1.2.0`.

*Use case:* UC-DEL-06, UC-DEL-02 · *Screens:* SCR-DEF-07

### Step 15 · Read the readiness report

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Release readiness — SpecItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Release candidate 1.3.0").font(.title2)
      Pill(text: "candidate", tint: "#868e96")
      Text("since v1.2.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Decide release…  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top)
    }
    SegmentedControl(items: ["Readiness", "Notes", "History"], selected: "Readiness")
    VStack(alignment: .leading, spacing: 6) {
      Text("5 of 6 clean, 1 warning").font(.headline)
      List {
        Row("F-7 Location notes", subtitle: "accepted · review approved", detail: "clean")
        Row("F-8 Cast and crew roster", subtitle: "accepted · review waived by ben", detail: "warning").selected().callout(1)
        Row("F-9 Shoot day calendar", subtitle: "accepted · review approved", detail: "clean")
        Row("F-10 Share a sheet by link", subtitle: "accepted · review approved", detail: "clean")
        Row("F-12 Call times per department", subtitle: "accepted · review approved", detail: "clean")
        Row("Fixes: #52, #55", subtitle: "closed since v1.2.0", detail: "clean")
      }
    }
    HStack(spacing: 8) {
      Text("Severity at or above").font(.caption)
      Picker("Severity", selection: "high") { Text("critical"); Text("high"); Text("medium") }.labelsHidden().pickerStyle(.menu).callout(2)
      Spacer()
      Text("A recorded release cannot be changed; a mistake goes in the next release's notes.").font(.caption).foregroundStyle(.secondary)
    }
  }.padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-8 warns").font(.headline)
    HStack { IDChip(id: "F-8") }
    Text("Its review was waived by ben instead of approved. A warning does not block the release.").font(.caption)
    Button("Open F-8")
  }.padding(10).frame(width: 240)
} terminal: { AgentDock(tabs: ["Terminal"], lines: ["⏺ sio release check --since v1.2.0 --severity high", "  5 of 6 clean · 1 warning · 0 blockers"]) }
```

1. Open the **Readiness** tab. Each work item and fix since the last release has a result from `sio release check`: **clean**, **warning** or **blocks**. Select the warning row (#1); the inspector names the cause, and its chips open the item.
2. Change **Severity at or above** (#2) to see which open bugs would block. The list recomputes.
3. When nothing blocks, **Decide release…** (#3) is enabled. If a blocker remained, it would stay disabled, with a reason, unless you chose **Override** and gave a reason of your own.

**Why:** the report checks what you would otherwise have to remember: unaccepted items, open bugs at or above a severity, reviews neither approved nor waived, suspects and drafts left, and a failing documentation build. Nothing is written by reading it.

**What happens:** the count is text, "5 of 6 clean, 1 warning", not only a bar. A repository of the product that is not in the workspace shows a warning, and readiness cannot be called complete.

**Without the app:** `sio release check --since v1.2.0 --severity high` in the implementation project.

*Use case:* UC-DEL-01 · *Screens:* SCR-DEF-07

### Step 16 · Decide go and record the release

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Release gate").font(.title3); IDChip(id: "v1.3.0"); Text("CallSheet 1.3.0").font(.headline); Spacer() }
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Work items: F-7, F-8, F-9, F-10, F-12 and fixes #52, #55").font(.caption)
    Text("Readiness: 5 of 6 clean, 1 warning, 0 blockers").font(.caption).callout(1)
    Text("Notes: releases/draft-v1.3.0.md, edited by ana").font(.caption)
  }.padding(8).border(.separator).cornerRadius(6)
  VStack(alignment: .leading, spacing: 3) {
    Text("Going will").font(.subheadline)
    Text("· write the release record with these notes and you as the decider").font(.caption)
    Text("· tag v1.3.0; the record is permanent").font(.caption).callout(2)
  }
  HStack { Text("Acting as").font(.caption); Text("Product Owner").font(.caption) }
  TextEditor(text: "Reason (required for No-go)").frame(height: 48)
  HStack { Button("No-go  ⌘⌫").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Go  ⌘↩").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. Press **Decide release…** (⌘↩). Check the evidence (#1): the work items, the readiness result and the notes.
2. Read the consequence (#2): the release is recorded with a tag, and a recorded release cannot be changed.
3. Press **Go** (#3).

**Why:** go or no-go is always a person's decision, in every review preset. If you press **No-go** you must give a reason; nothing is recorded and the candidate stays, with your reason as a comment.

**What happens:** the release record is written under `releases/` with the notes, you as decider and the tag. The release view shows the release as recorded, read-only. The cards of its work items show **Accepted and delivered**, and the developers are told. If the tag exists or the working tree is not clean, the command refuses, the sheet shows why, and nothing is written. Your Inbox is empty again, apart from the change request F-12.CR-2, which waits for your next sitting.

**Without the app:** `sio release check`, then `sio release record 1.3.0 --notes-file releases/draft-v1.3.0.md --go-by human:ana --tag`

*Use case:* UC-DEL-03, UC-GATE-01 · *Screens:* DLG-GATE-01, SCR-DEF-07

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | An empty Inbox offers **Capture a feature…** only in its empty state; once decisions wait, a new user may not find where to file a feature. | Minor | Keep **New feature…** (⌘N) visible in the Define view's toolbar and name it in the Inbox's header menu. | Open — design gap |
| 2 | **File feature** starts an agent immediately; a PO who wants to edit the brief afterwards finds no edit, only a new feature or comment. | Minor | Say on the sheet that the brief is kept verbatim and further wishes go in as comments. | Open — design gap |
| 4 | The reviewer's findings and the agent's markers appear in two places (markers pane and comments); a new PO may answer a finding as if it were a marker. | Minor | Link each finding to its clause and label the markers pane "Questions for you". | Open — design gap |
| 5 | The gate mockup shows a chain "Then: 2 Design of F-12" after the Define gate, yet the design cannot be decided until the designer has designed it. | Major | The chain should list only gates that already have evidence; the design gate is a separate Inbox row later (step 8). | Fixed — DLG-GATE-01 chains only gates already waiting with evidence (I3) |
| 6 | The hand-off files design issues in a project that may not be in the workspace; the dry run is shown, but a new PO may not know that "add the project" is a workspace action. | Minor | Give the dry-run notice an **Add project…** button. | Open — UC-DEF-04 X5 |
| 7 | A design question sits in the PO's Inbox but is answered in MockItOut; without MockItOut installed the row is read-only and the answer path is a terminal command. | Minor | Show the exact comment command in the read-only view and let the PO answer as a comment from SpecItOut. | Open — UC-NAV-11 X1 |
| 9 | **Specifying** with the pill **architect review** reads as if the PO should act; the only action is to wait. | Minor | The inspector should say "Waiting on the architect, nothing for you to do". | Open — design gap |
| 10 | The journey asks for a change request "by editing" (UC-DEF-06, **Edit as change request…**, SCR-DEF-03), but both are stubs; only the **Change request…** sheet is designed. | Major | Design SCR-DEF-03 and UC-DEF-06, or drop "by editing" from JR-PO. | Open — design gap (V2) |
| 10 | The **Supersedes** list shows criteria by ID and text; a PO who wants to replace wording but not meaning cannot tell Additive from Revision. | Minor | Keep the explanatory text under the **Kind** control visible by default for first-time use. | Open — DLG-DEF-02 X1 |
| 12 | **Open build and run** leaves SpecItOut. A first-time user may not know the way back, and a PO without BuildItOut gets only terminal commands. | Major | Show "Return to SpecItOut" in the target app's toolbar; for the missing app, show the commands with a **Copy** button. | Open — UXQ-3 |
| 13 | UC-DEL-09 says the PO chooses **Accept**, but DLG-GATE-01's controls are named **Approve**, **Request changes**, **Reject**. | Minor | Name the primary control after the gate: **Accept**, **Go**, **Approve**. | Open — design gap |
| 14 | The **New release candidate** dialog has no design ID (UC-DEL-06 cites SCR-DEF-07 only), and the 1.3.0 version is proposed, not chosen. | Minor | Give the dialog a DLG ID and a version field the PO can overwrite. | Open — design gap |
| 16 | A recorded no-go is not in the plugins (UXQ-1); **No-go** records only a comment, so the history tab does not show it. | Minor | Say so in the sheet: "No-go is not recorded as a release". | Open — UXQ-1 |

## Screens that worked well

- **Inbox (SCR-SHELL-06) with the inspector (SCR-SHELL-04):** one list for everything that waits, with the owning app named on each row, so the PO never asks "where do I go for this?".
- **Gate sheet (DLG-GATE-01):** evidence first, then what the decision changes, then the controls; the same layout for the Define, Design, Accept and Release gates makes each one familiar after the first.
- **Feature board (SCR-DEF-01):** cards that explain why they are in a column, and a board that refuses dragging, keep the status honest.
- **Feature detail (SCR-DEF-02) markers pane:** the question, its options and the clause beside one answer field, so answering takes seconds and unblocks **Approve…** at once.
