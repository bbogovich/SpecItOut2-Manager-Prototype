---
title: "Prototyper: from a paragraph to a graduated prototype"
---
# Tutorial: Prototyper — from a paragraph to a graduated prototype

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-PROTO · **Journey:** JR-PROTO · **Apps:** SpecItOut (only to start the prototype), VibeItOut

## What you will do

You are Chris (`chris`), and you have an idea: a shot list for a film shoot. You will turn one paragraph into **ShotList-Prototype**, ask for a first feature in plain words, let the queue build it, answer one question an agent parked, read what was built, ask for a small change from the page you are reading, and finally graduate the prototype into SpecItOut projects.

By the end:

- ShotList-Prototype exists, with its documents (definition, design, specification) and its code, all written by prompts and queued issues;
- the run has built three issues, each by its own fresh agent, and you have answered the one question they raised;
- you have read the as-built site with the changes since your last look, and sent a change request from a sentence on a page;
- health and an audit say the prototype is ready, and the graduation decision is recorded with its known gaps;
- the prototype is frozen and read-only, and new SpecItOut projects carry its documents forward.

You do all of this in 16 steps. Nothing in VibeItOut asks you to approve anything (UXR-VIBE-003): your only decisions are the answer to a parked question and the graduation decision.

## You need

| Item | Detail |
|---|---|
| Apps | SpecItOut (only to start the prototype), then VibeItOut; the new prototype enables the `vibeitout` plugin in its own `.claude/settings.json`, and each graduated project enables `specitout` |
| Projects | None yet. An empty folder `~/Projects/ShotList-Prototype` (or one that does not exist). Optionally a GitHub account added in SpecItOut |
| Role | Prototyper. Acting as shows **Prototyper**; it is your only role, so the control only displays it |
| Time | About 40 minutes of your own attention; the queue runs for roughly 30 minutes more while you do other things |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Start the prototype from a paragraph

In three steps you describe the idea once, check what will be created, and land in VibeItOut ready to prompt.

### Step 1 · Describe the idea in SpecItOut

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "New prototype", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("New prototype").font(.title3)
  Form {
    TextField("Name", text: "ShotList-Prototype").callout(1)
    LabeledContent("Folder") { HStack { Text("~/Projects/ShotList-Prototype").font(.callout); Spacer(); Button("Choose…") } }
    Picker("Kind", selection: "app") { Text("app"); Text("library"); Text("cli"); Text("service") }
    HStack { Picker("Language", selection: "swift") { Text("swift") }; Picker("Platform", selection: "macos") { Text("macos") }; Picker("Template", selection: "swift-app") { Text("swift-app") } }
  }
  Text("Describe the idea").font(.headline)
  TextEditor(text: "A shot list for a film shoot: scenes, shots, takes and status. A script supervisor ticks off takes on an iPad on set and sees which shots remain.").frame(height: 90).callout(2)
  Text("Stored word for word as the prototype's first source, SRC-1.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent) }
}
.padding(16)
.frame(width: 600)
```

1. In SpecItOut choose **File ▸ New Project ▸ Prototype…** (⌥⇧⌘N), then type the name `ShotList-Prototype` (#1). Choose the folder with **Choose…**.
2. Leave kind **app**, language **swift**, platform **macos** and template **swift-app**, and type the paragraph in **Describe the idea** (#2).

**Why:** one paragraph is all a prototype needs to start. The sheet keeps it word for word as the prototype's first source, SRC-1, so every later document can be traced back to what you said.

**What happens:** the sheet fills in. **Create and open in VibeItOut** stays disabled until the description is not empty; the field says what the text is for.

**Without the app:** `vio init --name ShotList-Prototype --layout prototype --dir ~/Projects/ShotList-Prototype --impl-kind app --description "A shot list for a film shoot: …"`

*Use case:* UC-INIT-08, UC-VIBE-01 · *Screens:* DLG-INIT-03

### Step 2 · Check the plan and create it

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "New prototype: plan", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("New prototype").font(.title3)
  Text("ShotList-Prototype · ~/Projects/ShotList-Prototype · app · swift · macos").font(.callout)
  Text("Forge").font(.headline)
  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (ana-films/ShotList-Prototype, private)", selected: true); RadioButton("Stay local") }.callout(1)
  VStack(alignment: .leading, spacing: 4) {
    Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary)
    Button("Show full dry run")
  }.callout(2)
  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16)
.frame(width: 600)
```

1. Choose the forge (#1): **Create a GitHub repository** (owner, name and visibility are shown), or **Stay local**.
2. Read the plan line (#2). Click **Show full dry run** if you want every file listed.
3. Click **Create and open in VibeItOut** (#3).

**Why:** the plan line is the dry run of `vio init`. It is your confirmation: there is no gate, and nothing is written until you click.

**What happens:** the app runs the command and shows its output as it runs. Code lives on `main`; the documents live on an orphan `docs` branch checked out beside it as `ShotList-Prototype.docs`; issues live on their own `issues` branch. The prototype joins the workspace and appears under **Prototypes** in every app's sidebar.

**Without the app:** the same `vio init …` command with `--apply` added; `vio issues forge --create github --owner ana-films --name ShotList-Prototype --private` for the repository.

*Use case:* UC-INIT-08, UC-VIBE-01 · *Screens:* DLG-INIT-03

### Step 3 · Land in VibeItOut on the Prompt view

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "ShotList-Prototype — VibeItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Prompt", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Prompt").font(.title2); Spacer(); Button("Plan from a document…"); Checkbox("Queue after each prompt") }
    Text("Nothing prompted yet. The description is in the prompt line below, not sent.").font(.callout).foregroundStyle(.secondary)
    Spacer()
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["Claude is waiting for you to answer the folder trust prompt in the terminal.", "  Do you trust the files in this folder?   ❯ 1. Yes, proceed   2. No", "> A shot list for a film shoot: scenes, shots, takes and status. …  (not sent)"])
}
```

1. Click **Open in VibeItOut** if the sheet offers it. SpecItOut opens `vibeitout://open?project=…`; the prototype window opens on the **Prompt** view.
2. If the dock says Claude is waiting for the folder trust question, click into the terminal in the dock and answer it yourself.

**Why:** the app never types into a folder you have not cleared, and it never answers a trust or permission prompt for you (UXR-SESS-001). Your paragraph is already in the prompt line, so the first prompt is one keystroke away.

**What happens:** the window shows VibeItOut's four views, **Prompt**, **Run**, **Site** and **Health** (⌘1 to ⌘4), and **Acting as Prototyper**. The dock holds the **Chat · vibe-change** tab. The prompt is held, not sent, until the folder is trusted.

**Without the app:** open `claude` in `~/Projects/ShotList-Prototype` and answer the trust question there.

*Use case:* UC-INIT-08, UC-VIBE-01 · *Screens:* SCR-VIBE-02, SCR-SESS-01

## Part 2 · Ask for a feature

In two steps you say what you want and read what the conversation wrote.

### Step 4 · Prompt for shots grouped by scene

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt view — first prompt", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Prompt", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Prompt").font(.title2); Spacer(); Button("Plan from a document…"); Checkbox("Queue after each prompt", isOn: true).callout(1) }
    VStack(alignment: .leading, spacing: 4) {
      Text("Last prompt · 09:12").font(.caption).foregroundStyle(.secondary)
      Text("Show the shots grouped by scene, with a status per shot.")
      Text("Working: classifying…").font(.caption).foregroundStyle(.secondary)
    }
    .padding(8).border(.separator).cornerRadius(6)
    Spacer()
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["> Show the shots grouped by scene, with a status per shot.", "⏺ classify: feature", "⏺ define F-1 · design UC-LIST-01, SCR-LIST-01 …", "> Describe a change, or ask anything about the prototype…"])
}
```

1. Tick **Queue after each prompt** (#1).
2. Click in the dock's prompt line and type `Show the shots grouped by scene, with a status per shot.` Press Return.

**Why:** the chat session runs the `vibe-change` skill; it never writes code (UXR-VIBE-001). Ticking **Queue after each prompt** lets the issues it files go straight into the queue instead of waiting at `ready` for you to add them.

**What happens:** the dock tab shows working. The session classifies the prompt as a feature, then writes the definition (a feature with criteria), the design (use cases, screens, mockups) and the specification (requirements with test cases), and files one issue per piece of work at `ready`, each quoting your sentence. A vague prompt would instead get a question back in the chat, with nothing written meanwhile.

**Without the app:** in a Claude session in the prototype folder, describe the work; the `vibe-change` skill does the rest. `vio issues list --label ready` shows what it filed.

*Use case:* UC-VIBE-02 · *Screens:* SCR-VIBE-02, SCR-SESS-01

### Step 5 · Read what the prompt created

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt view — result", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Prompt", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Prompt").font(.title2); Spacer(); Button("Plan from a document…"); Checkbox("Queue after each prompt", isOn: true) }
    VStack(alignment: .leading, spacing: 4) {
      Text("Last prompt · 09:12").font(.caption).foregroundStyle(.secondary)
      Text("Show the shots grouped by scene, with a status per shot.")
      Text("Classified: feature · documents 0.1.0 → 0.2.0").font(.caption).foregroundStyle(.secondary)
    }
    .padding(8).border(.separator).cornerRadius(6)
    VStack(alignment: .leading, spacing: 6) {
      Text("Created or changed by this prompt").font(.headline)
      HStack(spacing: 6) { IDChip(id: "F-1"); IDChip(id: "UC-LIST-01"); IDChip(id: "SCR-LIST-01"); IDChip(id: "R-SHOT-001"); IDChip(id: "R-SHOT-002"); IDChip(id: "TC-1") }
      Text("Issues filed at ready").font(.caption).foregroundStyle(.secondary)
      HStack(spacing: 6) { IDChip(id: "#1"); IDChip(id: "#2"); IDChip(id: "#3") }.callout(1)
    }
    .padding(8)
    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary)
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Selected").font(.headline)
    IDChip(id: "#2")
    Text("Status per shot").font(.callout)
    Text("Quotes the prompt, cites R-SHOT-002").font(.caption).foregroundStyle(.secondary)
    Button("Open in Run").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["⏺ vio issues create … --label ready  → #1, #2, #3", "⏺ vio-docs check  ✓", "> Describe a change, or ask anything about the prototype…"])
}
```

1. Read the chips under **Created or changed by this prompt**; click the issue chip **#2** (#1).
2. In the inspector, click **Open in Run** (#2).

**Why:** the Prompt view lists, as chips, everything the prompt wrote and every issue it filed, and says plainly that no code was changed. You check scope here, before any code exists.

**What happens:** each chip opens its item in the **Site** view; an issue chip selects the issue. The documents went up one minor version (0.1.0 → 0.2.0). Because you ticked **Queue after each prompt**, #1, #2 and #3 are already queued as planned, and the **Run** view opens on them.

**Without the app:** `vio issues list --label ready`; if you did not tick the box, `vio issues enqueue --action implement --plan 1,2,3`.

*Use case:* UC-VIBE-02 · *Screens:* SCR-VIBE-02

## Part 3 · Run the queue

In four steps you press Play, watch the agents, notice a question waiting for you, and answer it.

### Step 6 · Press Play

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Run view — Play", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Run", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Run").font(.title2)
      Pill(text: "stopped", tint: "#868e96")
      Spacer()
      HStack(spacing: 6) {
        Button("Play", systemImage: "play.fill").buttonStyle(.borderedProminent).callout(1, alignment: .top)
        Button("Pause", systemImage: "pause.fill")
        Button("Stop", systemImage: "stop.fill")
      }
      Pill(text: "code: green", tint: "#2f9e44")
    }
    List {
      Row("#1 Group shots by scene", subtitle: "S1: Core list · planned", detail: "planned")
      Row("#2 Status per shot", subtitle: "S1: Core list · planned", detail: "planned")
      Row("#3 Scene header with shot counts", subtitle: "S1: Core list · planned", detail: "planned")
    }
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["> Describe a change, or ask anything about the prototype…"])
}
```

1. In the **Run** view (⌘2), click **Play** (#1), or press ⌥⌘P.

**Why:** the queue is how code gets written: one issue at a time, each by a fresh agent that sees only that issue and the documents it cites. Pausing and stopping stay in your hands.

**What happens:** the state changes to **playing** with a run id and the start time. The first planned entry whose dependencies are done, #1, becomes **in-progress**, and the dock gains a tab **Runner · #1**.

**Without the app:** `vio run play`, then `vio run next` for each issue handed to a fresh `prototype-implementer` agent (the `vibe-run` skill).

*Use case:* UC-VIBE-04 · *Screens:* SCR-VIBE-01

### Step 7 · Watch one fresh agent per issue

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Run view — running", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Run", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Run").font(.title2)
      Pill(text: "playing", tint: "#2f9e44")
      Text("run r1 · since 09:20").font(.caption).foregroundStyle(.secondary)
      Spacer()
      HStack(spacing: 6) {
        Button("Play", systemImage: "play.fill")
        Button("Pause", systemImage: "pause.fill")
        Button("Stop", systemImage: "stop.fill")
      }
      Pill(text: "code: green", tint: "#2f9e44")
    }
    List {
      Row("#1 Group shots by scene", subtitle: "S1: Core list · finished 09:31", detail: "done")
      Row("#2 Status per shot", subtitle: "S1: Core list · implementer working", detail: "in-progress").selected()
      Row("#3 Scene header with shot counts", subtitle: "S1: Core list · waits for #2", detail: "waiting")
    }.callout(1)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#2 in progress").font(.headline)
    IDChip(id: "#2")
    Text("Runner: prototype-implementer, fresh session").font(.caption)
    Text("Floors: tests · docs check · commit trailers").font(.caption).foregroundStyle(.secondary)
    Button("Open the runner").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 280)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Runner · #2", "Terminal"], lines: ["⏺ vio run next  → #2 handed to a fresh prototype-implementer", "⏺ swift test --filter ShotListTests", "  ✓ 6 passed", "⏺ vio commit 2 --summary \"Add status per shot\""])
}
```

1. Watch the queue (#1): #1 is **done** and #2 is **in-progress**. The sidebar's **Agents** section and the dock show one dot per session.
2. Click **Open the runner** (#2) to read what the agent is doing in its tab.

**Why:** each agent starts clean, writes the tests first, then the code and the document changes, and may finish only when tests pass, the documents check is clean and its commits carry the `Issue:`, `Docs:` and `Spec-Ref:` trailers. Those floors stand in for approval.

**What happens:** when #1 finished its issue closed and its runner session ended; the run took the next entry in a new session, **Runner · #2**. A green dot means working; if a runner stops at a permission prompt its dot turns amber and flashes, and you answer in that terminal yourself because the app never types into a permission prompt.

**Without the app:** `vio run status`; the sessions are the `prototype-implementer` agents your `vibe-run` session started.

*Use case:* UC-VIBE-04, UC-SESS-02 · *Screens:* SCR-VIBE-01, SCR-SESS-01

### Step 8 · See the question waiting in the Inbox

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — VibeItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Run", role: "Prototyper", selection: "Inbox", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Prototyper").font(.title2); Text("1 decision").font(.callout).foregroundStyle(.secondary) }
    List {
      Section("ShotList-Prototype") {
        Row("Answer · #2 Status per shot", subtitle: "needs-clarification · waiting 4 min", detail: "VibeItOut").selected().callout(1)
      }
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "#2"); Pill(text: "needs-clarification", tint: "#f08c00") }
    Text("R-SHOT-002 does not say which status values a shot can have. The implementer stopped and asked. #3 waits behind it.").font(.caption)
    Button("Answer…  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Runner · #3", "Terminal"], lines: ["⏺ #2 finished as failed: clarification", "⏺ vio run next  → #3 skipped, depends on #2", "  (run continues with entries that do not depend on #2)"])
}
```

1. A notification, or a badge of **1** on **Inbox** in the sidebar, tells you something waits. Open **Inbox** (⇧⌘I) and select **Answer · #2 Status per shot** (#1).
2. Read the evidence in the inspector, then click **Answer…** (#2) or press ⌘↩.

**Why:** the implementer could not settle a question, so it commented it on the issue, labelled the issue `needs-clarification` and finished the entry as failed with the reason "clarification". The run goes on with entries that do not depend on it, so nothing else stalls.

**What happens:** the **Run** view shows #2 in red with the reason, and #3 as blocked behind it. The Inbox shows exactly one row, because in a prototype a parked question is the only thing that can wait on you.

**Without the app:** `vio issues list --label needs-clarification`, then `vio issues comments 2` to read the question.

*Use case:* UC-VIBE-05 · *Screens:* SCR-SHELL-06, SCR-VIBE-01

### Step 9 · Answer the parked question

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Answer a parked question", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer #2").font(.title3); IDChip(id: "#2"); Pill(text: "needs-clarification", tint: "#f08c00") }
  Text("Status per shot").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Text("Question from the implementer, 09:44").font(.caption).foregroundStyle(.secondary)
    Text("R-SHOT-002 says each shot has a status but not its values. Should the status be a fixed list (planned, shot, printed) or free text?")
  }
  .padding(8).border(.separator).cornerRadius(6)
  RadioGroup("Options offered") { RadioButton("A fixed list: planned, shot, printed", selected: true).callout(1, alignment: .top); RadioButton("Free text") }
  TextField("Add detail", text: "Shown as a coloured chip; the first value is planned.").callout(2)
  Text("Waiting behind it: #3 Scene header with shot counts").font(.caption).foregroundStyle(.secondary)
  HStack { Button("Open R-SHOT-002"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16).frame(width: 520)
```

1. Pick **A fixed list: planned, shot, printed** (#1).
2. Type the detail (#2): "Shown as a coloured chip; the first value is planned."
3. Click **Answer and re-queue** (#3), or press ⌘↩.

**Why:** a clarification only picks between options the agent already understood. Your answer is a comment on the issue under your name, not an approval. If your answer changes what was defined, use **Also prompt a change** instead, and the issue stays parked until you confirm.

**What happens:** the issue's label moves to `feedback-provided` and then `ready`; #2 is queued again as planned and #3 returns to waiting. The Inbox row leaves and, since the run is still playing, #2 is taken in its turn by a new fresh agent.

**Without the app:** the `vibe-answer` skill, or by hand: `vio issues comment 2 --body "…"`, move the labels to `feedback-provided` then `ready`, and `vio issues enqueue --action implement --plan 2`.

*Use case:* UC-VIBE-05 · *Screens:* DLG-VIBE-01, SCR-SHELL-06

## Part 4 · Read what was built, and ask for a change in place

In two steps you read the site with its changes marked, and send a prompt from the very sentence you want changed.

### Step 10 · Read the as-built site with the changes since your last look

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Site view", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Site", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Picker("Tier", selection: "Specification") { Text("Definition"); Text("Design"); Text("Specification"); Text("Implementation") }.pickerStyle(.segmented)
      Spacer()
      Pill(text: "7 changed since 09:00", tint: "#e8590c").callout(1)
      Button("Compare versions…", systemImage: "arrow.triangle.2.circlepath")
      Button("Mark all as seen").callout(3, alignment: .top)
    }
    VStack(alignment: .leading, spacing: 8) {
      Text("R-SHOT-002 Status per shot").font(.title3)
      HStack(spacing: 6) { Pill(text: "changed", tint: "#e8590c"); Text("0.2.0 → 0.2.3").font(.caption).foregroundStyle(.secondary) }
      Text("C1: Each shot has a status: planned, shot or printed.").background("#fff3bf").callout(2)
      Text("C2: A new shot starts as planned.")
      Text("TC-2 A shot can be changed from planned to shot.").font(.callout)
    }
    .padding(12).border(.separator).cornerRadius(6)
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changed since last look").font(.headline)
    Row("R-SHOT-002", subtitle: "changed · C1 made precise")
    Row("UC-LIST-01", subtitle: "new")
    Row("SCR-LIST-01", subtitle: "new")
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Runner · #3"], lines: ["⏺ vio commit 3 --summary \"Scene header with shot counts\"", "⏺ run r1: 3 of 3 done"])
}
```

1. Open **Site** (⌘3) and click the strip **7 changed since 09:00** (#1) to list the changed items.
2. Click **R-SHOT-002** in the list; the page opens at the item and shows the change against the version you last saw (#2): your answer is now clause C1.
3. When you have read enough, click **Mark all as seen** (#3).

**Why:** after a run you do not want to reread everything. The site is the as-built documents, rebuilt, with marks only where something moved. It also shows the code: a source file opens in a read-only code view (UXR-VIBE-001).

**What happens:** changed blocks are highlighted and the last-look pointer moves to the current versions; the strip reads "Nothing changed since 09:52" with the last three changes. Use the **Tier** picker to switch between definition, design, specification and the implementation site.

**Without the app:** `vio-docs build`, then open `site/`; `vio-docs changes <from> <to> --tier definition` lists what changed between two versions.

*Use case:* UC-VIBE-06 · *Screens:* SCR-VIBE-03, SCR-DOC-01

### Step 11 · Prompt about a clause

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt about this", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  Text("Prompt about this").font(.title3)
  VStack(alignment: .leading, spacing: 4) {
    HStack { IDChip(id: "R-SHOT-002"); Text("C1").font(.caption) }
    Text("Each shot has a status: planned, shot or printed.").font(.callout)
  }
  .padding(8).border(.separator).cornerRadius(6)
  Text("or, for code: Sources/ShotList/ShotStore.swift:84-97").font(.caption).foregroundStyle(.secondary)
  TextField("What do you want?", text: "Add a retake status for shots that must be filmed again.").frame(height: 70).callout(1)
  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 480)
```

1. Select the sentence C1 on the page, click **Prompt about this** (or press ⌥⌘A), and type what you want (#1): "Add a retake status for shots that must be filmed again."
2. Click **Send to the chat session** (#2), or press ⌘↩.

**Why:** the sheet starts the prompt with the exact clause quoted, so the session cannot misread which requirement you mean, and the issue it files will cite it. The sheet only sends words; it never edits code.

**What happens:** the app switches to the **Prompt** view, where your prompt has arrived with its citation. The session handles it as in step 4: it amends the specification, adds a minor version, and files a new issue at `ready`, which the running queue picks up in its turn.

**Without the app:** type into the Claude session: "About R-SHOT-002 C1: add a retake status for shots that must be filmed again."

*Use case:* UC-VIBE-07, UC-VIBE-02 · *Screens:* DLG-VIBE-03, SCR-VIBE-03, SCR-VIBE-02

## Part 5 · Check the prototype and graduate

In five steps you check health, run an audit, record why you graduate, freeze the prototype and open the new projects.

### Step 12 · Check health

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Health view", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Health", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 10) {
    Text("Health").font(.title2)
    HStack(spacing: 12) {
      VStack(alignment: .leading) { Text("Status").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Code").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Audit").font(.caption); Pill(text: "due · 4 since audit", tint: "#e03131") }
      Spacer()
      Button("Run tests").callout(1, alignment: .top)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Files changed most often").font(.headline)
      List {
        Row("Sources/ShotList/ShotStore.swift", subtitle: "4 of the last 4 issues")
        Row("Sources/ShotList/ListView.swift", subtitle: "3 of the last 4 issues")
      }
    }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Advice").font(.headline)
    Text("Code is yellow: two files change in every issue. An audit is due; refactor issues will be queued at high priority.").font(.caption)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Terminal"], lines: ["⏺ vio health --run-tests", "  ✓ 21 passed", "  status: yellow · code_status: yellow · audit_due: true · since_audit: 4"])
}
```

1. Open **Health** (⌘4) and click **Run tests** (#1).

**Why:** the Run view's health chip (**code: yellow**) is a summary; this view says why, which files change most often, and whether an audit is due. A red code status would hold new features back (they wait with the reason shown), but refactor issues would still run.

**What happens:** the result appears and the status updates. The view is read-only apart from **Run tests**, **Run audit** and **Graduate…**; clicking a hot-spot file opens it in the code view with no edit action.

**Without the app:** `vio health --run-tests`; the `vibe-status` skill reports run, queue, health, audit and changes in five lines.

*Use case:* UC-VIBE-08, UC-VIBE-09 · *Screens:* SCR-VIBE-04, SCR-VIBE-01

### Step 13 · Run the audit

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Health view — audit", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Health", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 10) {
    Text("Health").font(.title2)
    HStack(spacing: 12) {
      VStack(alignment: .leading) { Text("Status").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Code").font(.caption); Pill(text: "yellow", tint: "#f08c00") }
      VStack(alignment: .leading) { Text("Audit").font(.caption); Pill(text: "due · 4 since audit", tint: "#e03131") }
    }
    HStack(spacing: 8) {
      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).callout(1, alignment: .top)
      Text("Files an audit issue, corrects documents, queues refactors.").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Graduate…", systemImage: "flag")
    }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Advice").font(.headline)
    Text("The run is stopped, so the audit can start.").font(.caption)
  }
  .padding(10).frame(width: 260)
} terminal: {
  AgentDock(tabs: ["Chat · vibe-change", "Audit"], lines: ["⏺ vibe-audit: auditors reading definition, design, specification, site", "⏺ corrected 2 documents; docs check ✓", "⏺ code-auditor filed #5 Extract ShotStore sorting (refactor, high)", "⏺ audit done · 0 since audit"])
}
```

1. When the run has finished, click **Run audit** (#1) and confirm the audit issue's title.

**Why:** an audit is the prototype's own review: it corrects the documents against what was built and files refactor issues for what the code needs. It is disabled while the run is playing a feature, so the audit sees a settled prototype.

**What happens:** an audit session opens in the dock as a chat-style tab and runs the `vibe-audit` skill. When it is done the app marks the audit; the Health view shows "audit done, 0 since audit". Refactor issues such as #5 sit in the queue at high priority; press **Play** once more to run them. If a document correction fails the check, the audit session stays open for you and the audit is not marked done.

**Without the app:** the `vibe-audit` skill in a Claude session, then `vio health --mark-audit`.

*Use case:* UC-VIBE-08 · *Screens:* SCR-VIBE-04, SCR-SESS-01

### Step 14 · Run the graduation check and accept known gaps

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Graduate wizard: check", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Graduate ShotList-Prototype").font(.title3); Spacer(); Text("Step 1 of 5 · Check").font(.caption).foregroundStyle(.secondary) }
  VStack(alignment: .leading, spacing: 3) {
    Label("Worktrees clean", systemImage: "checkmark.circle.fill")
    Label("Documents check passes, no drafts or suspects", systemImage: "checkmark.circle.fill")
    Label("Acceptance criteria and test cases present", systemImage: "checkmark.circle.fill")
    Label("Design coverage: 2 screens have no mockup", systemImage: "exclamationmark.triangle.fill").callout(1)
    Label("No open questions", systemImage: "checkmark.circle.fill")
    Label("Health is yellow, not red", systemImage: "checkmark.circle.fill")
  }
  VStack(alignment: .leading, spacing: 4) {
    Text("Known gaps").font(.headline)
    TextField("Gap", text: "Two screens have no mockup; the export screen is drawn in the next project.").callout(2)
    Button("Add gap", systemImage: "plus").callout(3, alignment: .top)
  }
  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Next").buttonStyle(.borderedProminent) }
}
.padding(16).frame(width: 560)
```

1. In the **Health** view click **Graduate…**. The wizard checks readiness and lists each condition as passing or failing. Read the failing row (#1); it links to the view that would fix it.
2. If you accept it instead, type the gap in a sentence (#2).
3. Click **Add gap** (#3).

**Why:** graduation is only worth doing on a prototype that is ready, and the check says plainly where it is not. A gap you accept is recorded in your decision, so the SpecItOut projects start with it written down rather than forgotten.

**What happens:** the gap is listed under **Known gaps** and the row stays marked as accepted. Back and Cancel are available until the final **Graduate…**.

**Without the app:** `vio graduate --check [--run-tests]`; keep the gap for `--known-gap "…"` in step 15.

*Use case:* UC-VIBE-10 · *Screens:* DLG-VIBE-02, SCR-VIBE-04

### Step 15 · Record why, freeze, and choose the target projects

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Graduate wizard: decision and targets", device: .fit, chrome: "none")
VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Graduate ShotList-Prototype").font(.title3); Spacer(); Text("Decision, freeze and targets").font(.caption).foregroundStyle(.secondary) }
  Text("Why do you graduate?").font(.headline)
  TextField("Reason", text: "The list, status and scene header work on an iPad-sized window; the team wants the full lifecycle.").frame(height: 50).callout(1)
  Text("Freezing stops the run, tags main, docs and issues as proto-v0.3.5, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).callout(2)
  Form {
    TextField("Layout", text: "federated")
    TextField("Projects", text: "ShotList (definition), ShotList-Design, ShotList-Spec, ShotList-macOS")
  }.callout(3)
  Text("The prototype stays frozen and is never converted.").font(.caption)
  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).callout(4, alignment: .top) }
}
.padding(16).frame(width: 560)
```

1. Type why you graduate (#1). The app records this as the graduation decision; it is required before the freeze.
2. Read the freeze notice (#2): the run is stopped, `main`, `docs` and `issues` are tagged `proto-v0.3.5`, and the prototype becomes read-only. Confirm the freeze when asked.
3. Choose the layout (**federated**, consolidated or standalone) and the project names; for the implementation project choose its kind, language, platform and framework (#3).
4. Click **Graduate…** (#4), read the list of new repositories and files, and confirm.

**Why:** this is the one decision that is yours alone, and no agent confirms it. The prototype is never converted: graduation creates new SpecItOut repositories that carry its documents as sources, and the prototype stays behind as a record.

**What happens:** if a worktree has uncommitted changes the freeze is refused until you commit or discard them; if a target folder exists the wizard asks for another name and creates nothing. Otherwise the SpecItOut projects are created with the `specitout` plugin enabled and the `fast-track` preset, each referring back to the prototype.

**Without the app:** `vio source add --title "Graduation decision" --text "…"`, then `vio run stop`, `vio graduate --freeze --known-gap "Two screens have no mockup…" --apply`, then `vio graduate --to ShotList --name ShotList --layout federated --impl-kind app --lang swift --platform macos --apply`.

*Use case:* UC-VIBE-10 · *Screens:* DLG-VIBE-02

### Step 16 · See the prototype frozen and the product continue

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Frozen prototype — VibeItOut", device: .desktop, chrome: "macos")
SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Run", role: "Prototyper", selection: "ShotList-Prototype", inbox: 0) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Run").font(.title2)
      Pill(text: "frozen", tint: "#1c7ed6").callout(1)
      Text("Frozen at proto-v0.3.5 · graduated to ShotList, ShotList-Design, ShotList-Spec, ShotList-macOS").font(.caption).foregroundStyle(.secondary)
    }
    List {
      Row("#1 Group shots by scene", subtitle: "S1: Core list", detail: "done")
      Row("#2 Status per shot", subtitle: "S1: Core list", detail: "done")
      Row("#3 Scene header with shot counts", subtitle: "S1: Core list", detail: "done")
      Row("#4 Retake status", subtitle: "S1: Core list", detail: "done")
      Row("#5 Extract ShotStore sorting", subtitle: "refactor", detail: "done")
    }
    Text("Read-only: Play, prompts, answers and graduation are not offered.").font(.caption).foregroundStyle(.secondary).callout(2)
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["Prototype frozen. Open ShotList in SpecItOut to continue under the full lifecycle."])
}
```

1. Look at the **Run** view: the state reads **frozen** with **Frozen at proto-v0.3.5** and the projects it graduated to (#1).
2. Check that no view offers a write action (#2). **Site** and **Health** show what was frozen, and the health snapshot taken at freezing.
3. Open **ShotList** in SpecItOut from the sidebar; the implementation project, **ShotList-macOS**, opens in BuildItOut when it is installed.

**Why:** the prototype is now a record you can still read and cite. The product continues under the full lifecycle (definition, design, specification, implementation), where approvals do exist, in SpecItOut and BuildItOut.

**What happens:** the status strip's first line reads "frozen at proto-v0.3.5, graduated to ShotList"; the rest is read-only. Your known gap travels with the graduation decision into the new projects.

**Without the app:** `vio run status` shows the frozen run; continue in each new project folder with the `sio` commands and the `specitout` plugin, as for any SpecItOut project.

*Use case:* UC-VIBE-10, UC-VIBE-09 · *Screens:* SCR-VIBE-01, SCR-VIBE-04

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | The journey and UC-INIT-08 start in SpecItOut (File ▸ New Project ▸ Prototype…), but UC-VIBE-01 also starts in VibeItOut (New prototype…, ⌥⇧⌘N). Two entry points with two descriptions of the same sheet | Minor | State once which app owns the sheet and that the other entry opens it | Open — design gap |
| 2 | UC-INIT-08 and UC-VIBE-01 name **Show full dry run** / **Show plan** and an **Open in VibeItOut** button; DLG-INIT-03 draws only the plan line and **Create and open in VibeItOut** | Minor | Draw the dry-run button and settle on one button label | Open — design gap |
| 3 | The trust prompt in the dock is easy to miss because the prompt line looks ready | Minor | Give the dock a banner and mark the held prompt as "not sent" | Open — SCR-SESS-01 already specifies the state |
| 4 | **Queue after each prompt** decides whether issues are queued. If it is off, UC-VIBE-02 says issues wait at `ready` until "the person adds them", but no screen has an **Add to queue** control | Moderate | Add an **Add to queue** action in the Run view for ready issues | Open — design gap |
| 5 | The inspector in SCR-VIBE-02 shows only **Open in Run**, though the Selected item element says **Open in Site** as well | Minor | Draw both actions | Open — design gap |
| 8 | The Inbox is drawn only for SpecItOut (SCR-SHELL-06); VibeItOut's own Inbox, its role label and its **Answer…** primary action are inferred | Minor | Add a VibeItOut variant of SCR-SHELL-06 | Open — design gap |
| 9 | The sheet's "Options offered" has no preselected option when the agent had none, so **Answer and re-queue** looks disabled for no visible reason | Minor | Say "Choose an option or type an answer" under the disabled button | Open — design gap |
| 10 | Two last-look pointers exist: the Site view's (UC-VIBE-06) and SpecItOut's viewer's (UC-DOC-05); a person using both may see different "changed" marks | Minor | State that VibeItOut keeps its own pointer per tier and prototype | Open — design gap |
| 12 | UC-VIBE-09's five-line status strip is described but not drawn in SCR-VIBE-01 | Minor | Draw the strip | Open — design gap |
| 13 | **Run audit** is disabled while the run plays a feature, with no reason shown beside it | Minor | Show "Pause or stop the run first" | Open — design gap |
| 14 | The wizard says "Step 1 of 5" but the use case has check, gaps, decision, freeze, targets and confirmation; its steps are not named, and the first mockup shows **Graduate…** at step 1 | Moderate | Name the five steps and show **Next** until the last | Open — design gap |
| 15 | The **Layout** and **Projects** fields are drawn as text fields although layout is a choice of three | Minor | Use a picker for layout | Open — design gap |
| 16 | After graduation nothing in the Run view points to where each new project opens; the layout may create four projects | Minor | Link each target name in the frozen banner | Open — UXR-VIBE-002 asks for "where it graduated to" |

## Screens that worked well

- **Prompt view (SCR-VIBE-02):** the chips and the plain note "No code was changed" tell you the scope of a prompt before any code exists, and each chip is one click from its item.
- **Answer a parked question (DLG-VIBE-01):** the question, the options, the issues waiting behind it and a single **Answer and re-queue** button make the only decision VibeItOut asks of you quick to take.
- **As-built site with changes (SCR-VIBE-03):** the changed strip, highlighted clauses and **Prompt about this** on the clause itself shorten the path from reading to asking.
- **Graduate wizard (DLG-VIBE-02):** a visible check, an explicit place for known gaps and the one-line freeze notice make graduation a decision with its consequences in view.
