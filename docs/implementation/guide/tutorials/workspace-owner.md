---
title: "Workspace owner: set up a machine and start a product"
---
# Tutorial: Workspace owner — set up a machine and start a product

*Dec 19, 2026*

!!! info "Written during UX design"
    This tutorial was written during UX design, before the apps existed. It describes the intended behaviour of the SpecItOut suite; screens may differ from the finished apps. Where they differ from the design pages, the design pages count.

**Persona:** PER-ADM · **Journey:** JR-ADM · **Apps:** SpecItOut

## What you will do

You are `ana`, the owner of a fresh Mac. You will take it from nothing to a workspace called **Film tools** that holds your existing projects and a brand-new product, **CallSheet**, a call-sheet app for film crews.

By the end:

- every prerequisite on the setup checklist is ok (git, the agent CLI, python, the plugins, the vault);
- the workspace **Film tools** lists three projects you already had, and the one whose plugin was wrong enables the right plugin, with your consent to the exact change;
- GitHub is connected with a token that only the Keychain holds;
- the agents have the models you chose, and the roles of a project are held by aliases;
- CallSheet exists as four repositories (definition, design, specification, a macOS implementation), created only after you read the dry run and confirmed it in the gate sheet, and it appears in the sidebar.

You do it in 15 steps.

## You need

| Item | Detail |
|---|---|
| Apps | SpecItOut. No project is opened in another app. The plugins are installed by the checklist: `specitout` for the product projects, `vibeitout` for prototypes, `sio-vault` for the vault. A project enables exactly one of `specitout` or `vibeitout`, in its own `.claude/settings.json`; none is enabled for the whole user. |
| Projects | A folder `~/Projects/FilmTools` with three repositories you already have: ShotList-Prototype, RunOfShow-Prototype and CrewDirectory-Definition. CallSheet does not exist yet. |
| Role | Workspace owner (PER-ADM). Setup needs no role. From Step 10 on, **Acting as** shows the roles `ana` holds in the project you are in. |
| Other | A GitHub account (`ana-films`) and a token you can create with issue and repository scopes. |
| Time | About 40 minutes, most of it the checklist commands. |

## Reading the screens

Every picture is the app window (or sheet) at the moment of that step, drawn from the design's mockups.

- Numbered orange markers are your actions, in order; the numbered list under the picture matches them.
- Coloured chips are IDs; amber dots are agents waiting for you; green dots agents working.
- Commands in *Without the app* lines are what the same step is in a terminal or agent session.

## Part 1 · Check the machine

In three steps you launch SpecItOut for the first time, fix what the checklist finds missing and move on to the workspace.

### Step 1 · Read the setup checklist

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Welcome and setup checklist", device: .fit, chrome: "macos")

struct PrereqRow: View {
  var name: String
  var detail: String
  var state: String
  var tint: String = "#2f9e44"
  var fix: String = ""
  var fixN: Int = 0
  var body: some View {
    HStack(spacing: 10) {
      Circle().fill(tint).frame(width: 10, height: 10)
      VStack(alignment: .leading, spacing: 1) {
        Text(name).font(.callout)
        Text(detail).font(.caption).foregroundStyle(.secondary)
      }
      Spacer()
      Pill(text: state, tint: tint)
      if fixN > 0 { Button(fix).callout(fixN) } else if fix != "" { Button(fix) }
    }
    .padding(.vertical, 4)
  }
}

VStack(alignment: .leading, spacing: 12) {
  HStack(spacing: 10) {
    Icon("shippingbox").font(.largeTitle)
    VStack(alignment: .leading, spacing: 2) {
      Text("Welcome to SpecItOut").font(.title2)
      Text("The suite needs these tools on this Mac. Fix what is missing, then continue.").font(.callout).foregroundStyle(.secondary)
    }
  }
  List {
    PrereqRow(name: "git 2.45", detail: "Repositories, branches and worktrees", state: "ok")
    PrereqRow(name: "Claude Code 2.4", detail: "The agent CLI that runs agent sessions", state: "ok")
    PrereqRow(name: "python 3.12", detail: "The plugin clients run on it", state: "ok")
    PrereqRow(name: "SpecItOut plugin 1.39", detail: "sio, sio-docs, sio-cost, sio-delegate, sio-policy", state: "ok")
    PrereqRow(name: "SIO-Vault plugin", detail: "sio-vault: the knowledge vault", state: "missing", tint: "#e03131", fix: "Fix…", fixN: 1)
    PrereqRow(name: "VibeItOut plugin 0.8", detail: "vio, vio-docs: prototypes", state: "outdated", tint: "#f08c00", fix: "Fix…")
    PrereqRow(name: "Vault", detail: "~/.claude/specitout.json names no vault", state: "not set", tint: "#f08c00", fix: "Fix…")
    PrereqRow(name: "Plugin scope", detail: "No plugin is enabled at user level", state: "ok")
  }
  
  HStack {
    Button("Check again", systemImage: "arrow.clockwise")
    Text("5 of 8 ok · vault functions are unavailable until the vault is set").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Continue").buttonStyle(.borderedProminent)
  }
}
.padding(16)
.frame(width: 720)
```

1. Launch SpecItOut. With no workspace it opens the **Welcome and setup checklist** window instead of a workspace; the checks run while it is open.
2. Read the rows from the top. Each one shows its state, the version found and why the suite needs it. Click **Fix…** on the first row that is not ok, **SIO-Vault plugin** (#1).

**Why:** nothing else in the suite works until the tools are in place, so the checklist is a window of its own, before any workspace.

**What happens:** the row expands and shows the exact command that would fix it. Nothing has run yet. The window counts the rows: "5 of 8 ok". The **Plugin scope** row is ok because no plugin is enabled for the whole user; if one were, the row would be flagged with the settings change that removes it.

**Without the app:** `claude --version`, `git --version`, `python3 --version`, `sio --version`, `sio env` and `sio-vault stats` show each state.

*Use case:* UC-SET-01 · *Screens:* SCR-SET-01

### Step 2 · Run a fix with your consent

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Setup checklist — fix panel", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack(spacing: 10) {
    Circle().fill("#e03131").frame(width: 10, height: 10)
    VStack(alignment: .leading, spacing: 1) {
      Text("SIO-Vault plugin").font(.callout)
      Text("sio-vault: the knowledge vault").font(.caption).foregroundStyle(.secondary)
    }
    Spacer()
    Pill(text: "missing", tint: "#e03131")
  }
  VStack(alignment: .leading, spacing: 4) {
    Text("Fix SIO-Vault plugin").font(.headline)
    CodeBlock("claude plugin install sio-vault@specitout-plugins")
    HStack {
      Text("Runs on this Mac, in ~/.specitout. Nothing runs until you click Run.").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Cancel")
      Button("Run").buttonStyle(.borderedProminent).callout(1, alignment: .top)
    }
  }
  .padding(8).border(.separator).cornerRadius(6)
  Text("Output").font(.caption).foregroundStyle(.secondary)
  TerminalPane(lines: ["$ claude plugin install sio-vault@specitout-plugins", "✓ Installed sio-vault@specitout-plugins", "Checking again…  SIO-Vault plugin: ok"])
}
.padding(16)
.frame(width: 720)
```

1. Read the command in the fix panel and where it runs: on this Mac, in `~/.specitout`, never in your home folder.
2. Click **Run** (#1).

**Why:** the click on **Run** is your consent for each command. The app never installs or changes anything silently.

**What happens:** the output streams in the row; when the command ends the row is checked again and turns ok. If the command fails, the row stays red with the failing command, its output, **Retry** and **Show log** (DLG-CMN-04). A fix the app cannot do itself, such as an account sign-in, shows the steps for you and a **Check again** button instead. Repeat for **VibeItOut plugin** (outdated).

**Without the app:** `claude plugin install sio-vault@specitout-plugins`, then enable the plugin in the project's `.claude/settings.json`.

*Use case:* UC-SET-01 · *Screens:* SCR-SET-01, DLG-CMN-04

### Step 3 · Set the vault and continue

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Setup checklist — vault and Continue", device: .fit, chrome: "macos")

VStack(alignment: .leading, spacing: 10) {
  List {
    HStack(spacing: 10) { Circle().fill("#2f9e44").frame(width: 10, height: 10); Text("SIO-Vault plugin").font(.callout); Spacer(); Pill(text: "ok", tint: "#2f9e44") }
    HStack(spacing: 10) { Circle().fill("#2f9e44").frame(width: 10, height: 10); Text("VibeItOut plugin 0.9").font(.callout); Spacer(); Pill(text: "ok", tint: "#2f9e44") }
    HStack(spacing: 10) {
      Circle().fill("#f08c00").frame(width: 10, height: 10)
      VStack(alignment: .leading, spacing: 1) { Text("Vault").font(.callout); Text("~/.claude/specitout.json names no vault").font(.caption).foregroundStyle(.secondary) }
      Spacer(); Pill(text: "not set", tint: "#f08c00"); Button("Fix…").callout(1, alignment: .top)
    }
  }
  
  VStack(alignment: .leading, spacing: 4) {
    Text("Fix Vault").font(.headline)
    CodeBlock("  ~/.claude/specitout.json\n+ \"vault\": \"FilmNotes\",\n+ \"db\": \"~/Vaults/FilmNotes/vault.db\"")
    HStack { Text("Runs on this Mac. Nothing is written until you click Run.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Cancel"); Button("Run").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
  }
  .padding(8).border(.separator).cornerRadius(6)
  HStack {
    Button("Check again", systemImage: "arrow.clockwise").callout(3, alignment: .top)
    Text("8 of 8 ok · The suite is ready").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Continue").buttonStyle(.borderedProminent).callout(4, alignment: .top)
  }
}
.padding(16)
.frame(width: 720)
```

1. Click **Fix…** on the **Vault** row (#1).
2. Read the change to `~/.claude/specitout.json` and click **Run** (#2).
3. Click **Check again** (#3). It also runs on its own after each fix.
4. When no required row is open, **Continue** is the default button. Click it (#4).

**Why:** the vault is the first place the suite looks for facts and records findings. Without it **Continue** stays enabled, but the row says which vault functions are unavailable.

**What happens:** every row is ok and the window says "The suite is ready". **Continue** opens the **Workspace manager** with the **New workspace** sheet already open.

**Without the app:** `sio-vault stats` shows the configured vault; the vault is named in `~/.claude/specitout.json`.

*Use case:* UC-SET-01 · *Screens:* SCR-SET-01, SCR-SET-02

## Part 2 · A workspace and its projects

In four steps you create the workspace, scan for projects, fix the one with the wrong plugin and add all three.

### Step 4 · Create the workspace

```mockitdown
import SwiftUI
@Screen(title: "New workspace", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 12) {
  Text("New workspace").font(.title3)
  Form {
    TextField("Name", text: "Film tools").callout(1)
    LabeledContent("Projects folder") {
      HStack { Text("~/Projects/FilmTools").font(.callout); Spacer(); Button("Choose…").callout(2, alignment: .top) }
    }
  }
  Text("3 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16)
.frame(width: 520)
```

1. Type the name **Film tools** (#1).
2. Click **Choose…** and pick `~/Projects/FilmTools`, the folder that holds your repositories (#2).
3. Click **Create** (#3).

**Why:** a workspace groups the projects one person works on, on this machine. Every app of the suite opens the same workspaces.

**What happens:** the sheet counts what it finds below the folder ("3 projects found") and **Create** adds the workspace and opens it. Because you chose a folder, the **Add projects** sheet opens next with the scan result. No repository is touched. If the name were already used, **Create** would stay disabled and the field would say why.

**Without the app:** there is none; workspaces are kept by the apps in `~/.claude/specitout-workspaces.json`.

*Use case:* UC-SET-02 · *Screens:* DLG-SET-01, SCR-SET-02

### Step 5 · Read the scan

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Add projects", device: .fit, chrome: "none")

struct FoundRow: View {
  var name: String
  var kind: String
  var plugin: String
  var pin: String = ""
  var tint: String = "#2f9e44"
  var on: Bool = true
  var body: some View {
    HStack(spacing: 8) {
      Checkbox("", isOn: on).frame(width: 24)
      Text(name).font(.callout).frame(width: 190, alignment: .leading)
      Text(kind).font(.caption).frame(width: 120, alignment: .leading)
      Pill(text: plugin, tint: tint)
      Spacer()
      Text(pin).font(.caption).foregroundStyle(.secondary)
    }
    .padding(.vertical, 3)
  }
}

VStack(alignment: .leading, spacing: 10) {
  Text("Add projects").font(.title3)
  HStack { Text("~/Projects/FilmTools").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }
  Text("Found 3 repositories with .specitout/sdd.json").font(.caption).foregroundStyle(.secondary)
  List {
    FoundRow(name: "CrewDirectory-Definition", kind: "definition", plugin: "specitout ok")
    FoundRow(name: "ShotList-Prototype", kind: "prototype", plugin: "vibeitout ok")
    FoundRow(name: "RunOfShow-Prototype", kind: "prototype", plugin: "wrong plugin", tint: "#e03131", pin: "enables specitout")
  }
  .callout(1)
  HStack {
    Text("1 project needs its plugin fixed.").font(.caption).foregroundStyle("#e03131")
    Button("Fix…").callout(2, alignment: .top)
    Spacer()
    Button("Cancel"); Button("Add 3 projects").buttonStyle(.borderedProminent)
  }
}
.padding(16)
.frame(width: 700)
```

1. Read the rows (#1). The sheet scanned four folder levels deep; each repository with `.specitout/sdd.json` is a row with its kind, its plugin state and, for a downstream tier, its pin. Every row is ticked; you choose, not the app, and you could untick any of them.
2. **RunOfShow-Prototype** says "wrong plugin": it is a prototype but enables `specitout`. Click **Fix…** (#2).

**Why:** the plugin state decides whether a project can be worked on once added. A prototype must use VibeItOut and a product project SpecItOut; their workflows conflict, so a project has exactly one.

**What happens:** **Enable plugin for project** opens for the selected row. A row whose `sdd.json` cannot be read, or that has no `kind`, would show the reason, could not be ticked and would offer **Show file**.

**Without the app:** `find ~/Projects/FilmTools -name sdd.json -path '*/.specitout/*'`, then `sio env --project <dir>` for the kind, tiers and pin of each.

*Use case:* UC-SET-03 · *Screens:* DLG-SET-02

### Step 6 · Agree to the exact plugin change

```mockitdown
import SwiftUI
@Screen(title: "Enable plugin for project", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Enable the right plugin for RunOfShow-Prototype").font(.title3)
  VStack(alignment: .leading, spacing: 3) {
    Text("This project is a prototype (kind: prototype), so it must use vibeitout@specitout-plugins and not specitout@specitout-plugins.").font(.callout)
    Text("Today it enables: specitout@specitout-plugins.").font(.caption).foregroundStyle(.secondary)
  }
  Text("Change to .claude/settings.json").font(.headline)
  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }")
  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary)
  Checkbox("I agree to this change", isOn: true).callout(1)
  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16)
.frame(width: 560)
```

1. Read the finding and the diff of `.claude/settings.json`: the plugin to enable and the one to remove. Tick **I agree to this change** (#1).
2. Click **Apply** (#2).

**Why:** the app never changes plugin settings silently. **Apply** stays disabled until you tick the agreement, and the diff is exactly what is written.

**What happens:** the file is written and the flag disappears. The sheet notes that the change takes effect in a new agent session; running sessions of the project are listed with **Restart**. The change is not committed unless you choose **Commit with message**. If the project's `kind` were a list that mixes `prototype` with another kind, no change would be offered and the sheet would explain that a project has one workflow.

**Without the app:** edit `.claude/settings.json` so `enabledPlugins` has `vibeitout@specitout-plugins` and not `specitout@specitout-plugins`, then start a new session.

*Use case:* UC-SET-09, UC-SET-03 · *Screens:* DLG-SET-03

### Step 7 · Add the projects

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Add projects — all ok", device: .fit, chrome: "none")

struct FoundRow: View {
  var name: String
  var kind: String
  var plugin: String
  var tint: String = "#2f9e44"
  var body: some View {
    HStack(spacing: 8) {
      Checkbox("", isOn: true).frame(width: 24)
      Text(name).font(.callout).frame(width: 190, alignment: .leading)
      Text(kind).font(.caption).frame(width: 120, alignment: .leading)
      Pill(text: plugin, tint: tint)
      Spacer()
    }
    .padding(.vertical, 3)
  }
}

VStack(alignment: .leading, spacing: 10) {
  Text("Add projects").font(.title3)
  List {
    FoundRow(name: "CrewDirectory-Definition", kind: "definition", plugin: "specitout ok")
    FoundRow(name: "ShotList-Prototype", kind: "prototype", plugin: "vibeitout ok")
    FoundRow(name: "RunOfShow-Prototype", kind: "prototype", plugin: "vibeitout ok")
  }
  
  HStack {
    Text("All plugins ok.").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel"); Button("Add 3 projects").buttonStyle(.borderedProminent).callout(1, alignment: .top)
  }
}
.padding(16)
.frame(width: 700)
```

1. The flag is gone and RunOfShow-Prototype reads "vibeitout ok". Click **Add 3 projects** (#1).

**Why:** adding is a local, reversible choice, so there is no gate; nothing in any repository changes.

**What happens:** the sheet closes and the projects appear in the sidebar: CrewDirectory-Definition under **Products**, the two prototypes under **Prototypes**. A project added without fixing its plugin would be added with its flag shown in the sidebar, and its agent sessions would not start until it is fixed. You can take a project out again with **Remove from workspace** in the **Workspace manager**; the repository stays untouched.

**Without the app:** the list of projects is kept by the apps; `sio env --project <dir>` reads each project.

*Use case:* UC-SET-03 · *Screens:* DLG-SET-02, SCR-SHELL-02

## Part 3 · Connect and configure

In three steps you connect GitHub, choose the agents' models and say who holds which role.

### Step 8 · Connect GitHub with a token in the Keychain

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Settings — Accounts and forges", device: .fit, chrome: "macos")

VStack(alignment: .leading, spacing: 12) {
  Picker("Tab", selection: "Accounts and forges") {
    Text("General"); Text("Accounts and forges"); Text("Agents and models"); Text("Notifications"); Text("Terminal"); Text("Pricing")
  }.pickerStyle(.segmented)
  HStack { Text("Accounts").font(.headline); Spacer(); Button("Add account", systemImage: "plus").callout(1, alignment: .top) }
  Form {
    Picker("Forge", selection: "GitHub") { Text("GitHub"); Text("Gitea") }.callout(2)
    SecureField("Token", text: "••••••••••••••••••••••••").callout(3)
  }
  HStack(spacing: 8) {
    Button("Verify").callout(4, alignment: .top)
    Icon("checkmark.circle").foregroundStyle("#2f9e44")
    Text("Acts as ana-films · scopes: repo, issues").font(.caption)
  }
  HStack {
    Text("The token goes into the Keychain and is never shown again.").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).callout(5, alignment: .top)
  }
}
.padding(16)
.frame(width: 960)
```

1. Press ⌘, to open **Settings**, choose **Accounts and forges** and click **Add account** (#1).
2. Choose **GitHub** (#2). For Gitea the host and API base would be asked here.
3. Paste the token into the secure field (#3). The field never shows it again.
4. Click **Verify** (#4).
5. Click **Save** (#5).

**Why:** `sio` syncs a project's issues with the forge, and the token must live in one safe place. Only the Keychain holds it; everywhere else it is a name (`keychain:ana-films`), never text in a repository file, a log or a command line.

**What happens:** **Verify** calls GitHub and shows the account you act as and its scopes. If the token is rejected or lacks a scope, the account is not saved and the failing call and missing scope are shown (DLG-CMN-04). After **Save** the account row shows only its name and "Keychain". If the token expires later, the row turns red and the inbox shows "Token for ana-films stopped working" with **Replace token**.

**Without the app:** store the token with `security add-generic-password`, then `sio config set tokens.ana-films keychain:ana-films`.

*Use case:* UC-SET-05 · *Screens:* SCR-SET-03, DLG-CMN-04

### Step 9 · Choose the agents' models

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Settings — Agents and models", device: .fit, chrome: "macos")

VStack(alignment: .leading, spacing: 12) {
  Picker("Tab", selection: "Agents and models") {
    Text("General"); Text("Accounts and forges"); Text("Agents and models"); Text("Notifications"); Text("Terminal"); Text("Pricing")
  }.pickerStyle(.segmented)
  Text("Agent hosts").font(.headline)
  List {
    HStack { Text("Claude Code 2.4").frame(width: 180, alignment: .leading); Text("claude").font(.caption).monospaced().frame(width: 120, alignment: .leading); Pill(text: "default", tint: "#2f9e44"); Spacer(); Text("3 projects").font(.caption).foregroundStyle(.secondary) }
    HStack { Text("Qwen Code 0.9").frame(width: 180, alignment: .leading); Text("qwen").font(.caption).monospaced().frame(width: 120, alignment: .leading); Spacer(); Text("0 projects").font(.caption).foregroundStyle(.secondary) }
  }
  
  Text("Project host and start folder").font(.headline)
  Form {
    LabeledContent("ShotList-Prototype") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }.labelsHidden(); Text("starts in ~/Projects/FilmTools/ShotList").font(.caption).foregroundStyle(.secondary); Pill(text: "waiting for you", tint: "#f08c00").callout(1) } }
  }
  Text("Models and delegation").font(.headline)
  List {
    HStack { Text("implementer").frame(width: 160, alignment: .leading); Picker("Model", selection: "sonnet") { Text("sonnet") }.labelsHidden().callout(2); Spacer(); Toggle("Delegated", isOn: false) }
    HStack { Text("issue-reviewer").frame(width: 160, alignment: .leading); Picker("Model", selection: "opus") { Text("opus") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: true) }
    HStack { Text("vault-scribe").frame(width: 160, alignment: .leading); Picker("Model", selection: "haiku") { Text("haiku") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: true) }
  }
  
  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16)
.frame(width: 960)
```

1. Open **Agents and models**. Read **Project host and start folder** (#1): each project starts its sessions in its own folder, and "waiting for you" means Claude Code is showing its trust prompt in a terminal. The app sends nothing until you answer it there.
2. In **Models and delegation**, pick a model for each agent from the list the host offers (#2); here the implementer uses sonnet, the issue-reviewer opus and the vault-scribe haiku.
3. Click **Apply** (#3).

**Why:** the model decides what an agent costs and how well it judges. The start folder is always the project folder, or `~/.specitout` when no project applies, never your home folder, which would open on the trust prompt and trigger privacy prompts.

**What happens:** the changes are written through `sio config` and `sio-delegate`. A model the host does not offer is flagged and **Apply** names it. If no agent CLI were found, the tab would show how to install one and link back to the setup checklist.

**Without the app:** `sio config show`, `sio config set models.implementer sonnet`, `sio-delegate list`, `sio-delegate model issue-reviewer opus`.

*Use case:* UC-SET-07 · *Screens:* SCR-SET-03

### Step 10 · Assign roles by alias

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Project settings: roles", device: .fit, chrome: "none")

struct RoleRow: View {
  var role: String
  var handles: [String]
  var addN: Int = 0
  var body: some View {
    HStack(spacing: 8) {
      Text(role).font(.callout).frame(width: 140, alignment: .leading)
      ForEach(handles) { h in Chip(h) }
      Spacer()
      if addN > 0 { Button("Add", systemImage: "plus").callout(addN) } else { Button("Add", systemImage: "plus") }
    }
    .padding(.vertical, 2)
  }
}

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("CrewDirectory-Definition").font(.title3); Pill(text: "definition", tint: "#7048e8"); Spacer(); Text("acting as ana: Product Owner").font(.caption).foregroundStyle(.secondary) }
  Text("Roles").font(.headline)
  List {
    RoleRow(role: "Product Owner", handles: ["ana"])
    RoleRow(role: "Architect", handles: [])
    RoleRow(role: "Reviewer", handles: ["ben"], addN: 1)
  }
  
  Text("Handles are aliases. Real names and emails stay in the organization's private data.").font(.caption).foregroundStyle(.secondary)
  Text("Change to .specitout/sdd.json").font(.headline)
  CodeBlock("  \"roles\": {\n    \"product-owner\": [\"ana\"],\n+   \"reviewer\": [\"ben\"]\n  }").callout(2)
  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
}
.padding(16)
.frame(width: 640)
```

1. In the **Workspace manager** select **CrewDirectory-Definition** and click **Project settings…** (⌥⌘, from the sidebar does the same). Click the plus beside **Reviewer** and choose `ben` from the organization's aliases (#1).
2. Read the **Change to .specitout/sdd.json** diff (#2); it updates as you edit and is exactly what is saved.
3. Click **Save and commit** (#3).

**Why:** roles say who may decide which gate, by handle only, so no real name or email is written into a repository. A role may stay empty if the project does not use it.

**What happens:** `sdd.json` is committed with your alias as the author, and the sheet shows the roles you now hold. These are the choices of **Acting as** in that project. If a handle is not an organization alias, the field offers **Add alias**; if a role the review policy requires would be left with no handle, **Save and commit** names the gate that would have no decider and stays disabled. A project with uncommitted changes is not written.

**Without the app:** edit `roles` in `.specitout/sdd.json` and commit; there is no `sio roles` command yet (UXQ-1).

*Use case:* UC-SET-06 · *Screens:* SCR-SET-04

## Part 4 · Start the product CallSheet

In five steps you answer the wizard, read the dry run, confirm it in the gate sheet, choose the forge and see CallSheet in the sidebar.

### Step 11 · Answer the wizard's questions

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Initialize wizard — Product and layout", device: .fit, chrome: "macos")

HStack(alignment: .top, spacing: 0) {
  VStack(alignment: .leading, spacing: 10) {
    Text("New product").font(.headline)
    Label("1  Product and layout", systemImage: "circle.fill").foregroundStyle("#1c7ed6")
    Label("2  Kind, language, platform, template", systemImage: "circle")
    Label("3  Design tier", systemImage: "circle")
    Label("4  Plan", systemImage: "circle")
    Label("5  Forge", systemImage: "circle")
  }
  .padding(14).frame(width: 230)
  Divider()
  VStack(alignment: .leading, spacing: 10) {
    Text("Product and layout").font(.title3)
    Form {
      TextField("Name", text: "CallSheet").callout(1)
      LabeledContent("Folder") { HStack { Text("~/Projects/FilmTools/CallSheet").font(.callout); Spacer(); Button("Choose…") } }
      Picker("Layout", selection: "federated") { Text("federated"); Text("consolidated"); Text("standalone") }.callout(2)
    }
    Text("federated: one repository per tier. Makes CallSheet-Definition, CallSheet-Design, CallSheet-Spec and CallSheet-macOS.").font(.caption).foregroundStyle(.secondary)
    Text("sio init --name CallSheet --layout federated --dir ~/Projects/FilmTools/CallSheet").font(.caption).monospaced().foregroundStyle(.secondary)
    HStack { Spacer(); Button("Back"); Button("Next").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
  }
  .padding(14).frame(width: 650)
}
.frame(width: 920)
```

1. Choose **File > New Product…**, or click **Initialize…** in the **Workspace manager**. Type the product name **CallSheet** (#1) and choose the target folder `~/Projects/FilmTools/CallSheet`.
2. Choose the layout **federated** (#2). Each layout has a one-line explanation and the sheet lists the repositories it would make.
3. Click **Next** (#3). In step 2 give the implementation: kind app, language swift, platform macos, template swift-app, picked from the templates listed with the reason each matches. In step 3 set the design tier to **yes**.

**Why:** the layout decides how many repositories hold the tiers, and a wrong choice is costly to undo, so you answer first and see the plan after.

**What happens:** the command that your answers make is shown under the form and changes as you answer. Nothing is written. If the target folder already held a repository with `.specitout/sdd.json`, the step would name it and offer **Add to workspace** instead.

**Without the app:** `sio templates match --kind app --platform macos --language swift`, then `sio init --name CallSheet --layout federated --dir ~/Projects/FilmTools/CallSheet --design yes --impl-kind app --lang swift --platform macos --template swift-app`.

*Use case:* UC-INIT-01, UC-INIT-02 · *Screens:* SCR-INIT-01

### Step 12 · Read the dry run

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Initialize wizard — Plan", device: .fit, chrome: "macos")

struct PlanRepo: View {
  var name: String
  var branches: String
  var files: [String]
  var body: some View {
    VStack(alignment: .leading, spacing: 2) {
      HStack { Label(name, systemImage: "folder"); Spacer(); Text(branches).font(.caption).foregroundStyle(.secondary) }
      ForEach(files) { f in Text("  + " + f).font(.caption).monospaced().foregroundStyle("#2f9e44") }
    }
    .padding(.vertical, 3)
  }
}

HStack(alignment: .top, spacing: 0) {
  VStack(alignment: .leading, spacing: 10) {
    Text("New product").font(.headline)
    Label("1  Product and layout", systemImage: "checkmark.circle")
    Label("2  Kind, language, platform, template", systemImage: "checkmark.circle")
    Label("3  Design tier", systemImage: "checkmark.circle")
    Label("4  Plan", systemImage: "circle.fill").foregroundStyle("#1c7ed6")
    Label("5  Forge", systemImage: "circle")
  }
  .padding(14).frame(width: 230)
  Divider()
  VStack(alignment: .leading, spacing: 10) {
    Text("Plan: nothing is written until you confirm").font(.title3)
    Form {
      LabeledContent("Product") { Text("CallSheet") }
      LabeledContent("Layout") { Picker("Layout", selection: "federated") { Text("federated") }.labelsHidden() }
      LabeledContent("Design tier") { Picker("Design", selection: "yes") { Text("yes") }.labelsHidden() }
      LabeledContent("Implementation") { Text("app · swift · macos · template swift-app") }
    }
    Text("sio init --name CallSheet --layout federated --dir ~/Projects/FilmTools/CallSheet --design yes --impl-kind app --lang swift --platform macos --template swift-app").font(.caption).monospaced().foregroundStyle(.secondary)
    Banner(title: "1 warning", message: "~/Projects/FilmTools/CallSheet exists and is empty; it will be used.").callout(1)
    List {
      PlanRepo(name: "CallSheet-Definition", branches: "main · docs · issues", files: [".specitout/sdd.json", ".specitout/docs.json", "definition/areas.md", "site.yml"])
      PlanRepo(name: "CallSheet-Design", branches: "main · issues", files: [".specitout/sdd.json", "design/areas.md"])
      PlanRepo(name: "CallSheet-Spec", branches: "main · issues", files: [".specitout/sdd.json", "specification/areas.md"])
      PlanRepo(name: "CallSheet-macOS", branches: "main · issues", files: [".specitout/sdd.json", "Package.swift", ".claude/settings.json"])
    }
    .callout(2)
    HStack {
      Text("4 repositories · 14 files · 7 branches").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Back")
      Button("Confirm and apply…").buttonStyle(.borderedProminent).callout(3, alignment: .top)
    }
  }
  .padding(14).frame(width: 650)
}
.frame(width: 920)
```

1. Read the warnings first (#1). Here the target folder exists and is empty, so it will be used. A warning that is an error would show in red and disable **Confirm and apply…**; **Back** would let you change the answers and recompute the plan.
2. Read the plan (#2): one group per repository, with its branches, the files to create and the manifests. Open any file to see its content as it will be written. The footer counts "4 repositories · 14 files · 7 branches".
3. When you are satisfied, click **Confirm and apply…** (#3).

**Why:** initialization creates many repositories at once. The dry run is `sio init` without `--apply`; every file, branch and queue is listed before anything is written, and an agent never applies it on its own.

**What happens:** the gate sheet opens with this plan as its evidence. Until then no file or branch exists.

**Without the app:** run `sio init …` without `--apply` and read the plan it prints.

*Use case:* UC-INIT-03 · *Screens:* SCR-INIT-01

### Step 13 · Confirm in the gate sheet

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision — Initialize", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Initialize gate").font(.title3); IDChip(id: "CallSheet"); Text("New product").font(.headline) }
  Text("Written by agent project-initializer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Dry run: 4 repositories · 14 files · 7 branches").font(.caption)
    Text("1 warning, 0 errors: ~/Projects/FilmTools/CallSheet exists and is empty").font(.caption)
    Text("Bound to the plan shown in the wizard").font(.caption).foregroundStyle(.secondary)
  }
  .padding(8).border(.separator).cornerRadius(6).callout(1)
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· create CallSheet-Definition, CallSheet-Design, CallSheet-Spec and CallSheet-macOS").font(.caption)
    Text("· add each project to the workspace Film tools with the plugin its kind requires").font(.caption)
  }
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner") }.labelsHidden() }
  TextEditor(text: "Comment (optional for Approve)").frame(height: 40)
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent).callout(2, alignment: .top) }
}
.padding(16).frame(width: 600)
```

1. Read the **Evidence** (#1): the dry-run summary and its warnings.
2. Click **Approve** (#2), or press ⌘↩. **Cancel** (Esc) writes nothing and keeps your answers for the next try.

**Why:** this is the Initialize gate. Only a person confirms it, in a sheet a person opened. The decision is recorded with your alias and the time (`--actor human:ana`), and the apply creates exactly what was listed.

**What happens:** the decision is recorded and the apply starts. The same sheet decides every gate in the suite; this is the one you will see most when you work as Product Owner.

**Without the app:** run `sio init …` again with `--apply`; as the person running it, that run is your confirmation.

*Use case:* UC-INIT-03, UC-GATE-01 · *Screens:* DLG-GATE-01

### Step 14 · Choose where the repositories live

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Initialize wizard — Forge", device: .fit, chrome: "macos")

HStack(alignment: .top, spacing: 0) {
  VStack(alignment: .leading, spacing: 10) {
    Text("New product").font(.headline)
    Label("1  Product and layout", systemImage: "checkmark.circle")
    Label("2  Kind, language, platform, template", systemImage: "checkmark.circle")
    Label("3  Design tier", systemImage: "checkmark.circle")
    Label("4  Plan", systemImage: "checkmark.circle")
    Label("5  Forge", systemImage: "circle.fill").foregroundStyle("#1c7ed6")
  }
  .padding(14).frame(width: 230)
  Divider()
  VStack(alignment: .leading, spacing: 10) {
    Text("Created: 4 of 4 repositories").font(.title3)
    VStack(alignment: .leading, spacing: 2) {
      Label("CallSheet-Definition", systemImage: "checkmark.circle").foregroundStyle("#2f9e44")
      Label("CallSheet-Design", systemImage: "checkmark.circle").foregroundStyle("#2f9e44")
      Label("CallSheet-Spec", systemImage: "checkmark.circle").foregroundStyle("#2f9e44")
      Label("CallSheet-macOS", systemImage: "checkmark.circle").foregroundStyle("#2f9e44")
    }
    Text("Forge").font(.headline)
    RadioGroup("Forge", selection: "create") {
      RadioButton("Create repositories on GitHub")
      RadioButton("Connect existing")
      RadioButton("Stay local")
    }.callout(1)
    Text("ana-films / CallSheet-Definition, CallSheet-Design, CallSheet-Spec, CallSheet-macOS · private").font(.caption).foregroundStyle(.secondary).callout(2)
    HStack { Spacer(); Button("Create repositories").buttonStyle(.borderedProminent).callout(3, alignment: .top) }
  }
  .padding(14).frame(width: 650)
}
.frame(width: 920)
```

1. Watch the progress: each repository is listed as it is created.
2. In the **Forge** step choose **Create repositories on GitHub** (#1). The account is the one you saved in Step 8.
3. Check the owner, name and visibility shown for each repository (#2); change them if you want.
4. Click **Create repositories** (#3).

**Why:** the issues of each project sync with the forge through `sio`. **Stay local** is a valid choice that you can change later; a project can also record that you declined the forge so the app stops asking.

**What happens:** the repositories are created on GitHub and a first sync runs. Had a step failed, the window would list what was created and what was not, with **Retry from this step** and **Show log**. With no forge account, this step offers **Add account** (Step 8) or **Stay local**.

**Without the app:** `sio issues forge --create github --owner ana-films --name CallSheet-Definition --private`, once for each repository.

*Use case:* UC-INIT-01, UC-SET-05 · *Screens:* SCR-INIT-01

### Step 15 · See CallSheet in the sidebar

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "CallSheet is ready — SpecItOut", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "Film tools ▸ CallSheet-Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "Inbox", inbox: 0, dock: false) content: {
  VStack(alignment: .leading, spacing: 10) {
    Text("CallSheet is ready").font(.title2)
    Text("4 repositories created and added to the workspace Film tools.").font(.callout).foregroundStyle(.secondary)
    HStack(spacing: 8) { IDChip(id: "CallSheet-Definition"); IDChip(id: "CallSheet-Design"); IDChip(id: "CallSheet-Spec"); IDChip(id: "CallSheet-macOS") }
    HStack { Button("Open definition").buttonStyle(.borderedProminent).callout(1, alignment: .top); Button("Open the implementation project"); Button("Close") }
    Text("The implementation project opens in BuildItOut.").font(.caption).foregroundStyle(.secondary)
  }
  .padding(16)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("CallSheet-Definition").font(.headline)
    Pill(text: "definition", tint: "#7048e8")
    Text("plugin: specitout ✓").font(.caption)
    Text("forge: github ana-films/CallSheet-Definition").font(.caption)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock()
}
```

1. The window says **CallSheet is ready**. Look at the sidebar: CallSheet appears under **Products** with its tiers. Click **Open definition** (#1).

**Why:** the first-launch path ends in a working workspace. The new projects are in the workspace with the plugin their kind requires, so the first agent session in any of them starts without further setup.

**What happens:** the definition opens in SpecItOut under **Define**. The implementation project belongs to BuildItOut; **Open the implementation project** opens it there with a deep link, or shows it read-only here if BuildItOut is not installed. **Acting as** lists the roles you hold in the project (⌥⌘R); roles are set in **Project settings…**, as in Step 10. Press ⇧⌘I for the **Inbox**: it is empty until something waits on you.

**Without the app:** `sio env --project ~/Projects/FilmTools/CallSheet/CallSheet-Definition` shows the kind, the tiers and the pin.

*Use case:* UC-INIT-01, UC-SET-04, UC-NAV-01 · *Screens:* SCR-INIT-01, SCR-SHELL-01, SCR-SHELL-02, DLG-SHELL-02

## Usability review

| Step | Problem a new user may hit | Severity | Fix | Status |
|---|---|---|---|---|
| 1 | The checklist is the whole first impression; a non-ok row such as "outdated" gives no hint whether it blocks **Continue**. | Minor | Mark each row Required or Optional. | Open — design gap |
| 3 | The design says the **Vault** row has a **Fix…** but not what it does: which vault is chosen, or created, and where. | Moderate | Define the vault fix (choose an existing vault or create one) and show it as a diff. | Open — design gap |
| 4 | The journey cites UC-SET-08 for models, but UC-SET-08 is Set preferences; models are UC-SET-07. | Minor | Correct JR-ADM to UC-SET-07. | Open — design gap |
| 5 | A project in a nested folder or already in another workspace: the scan shows "already in the workspace" but not which. | Minor | Name the workspace in the disabled row. | Open — design gap |
| 8 | The Accounts and forges tab has no mockup, so labels such as **Add account**, **Verify** and the secure field come from the use case only. | Moderate | Draw the tab. | Open — design gap |
| 9 | "waiting for you" on a project's trust state is easy to miss; the only way forward is the terminal. | Moderate | Show a banner with **Show terminal** (the state clause names it) beside the row. | Open — design gap |
| 10 | Which roles apply to a prototype or a definition project is not stated; the sheet always lists all seven. | Minor | List only the roles the project kind uses. | Open — design gap |
| 11 | The wizard shows only the Plan step; steps 1 to 3 and 5 have no mockup, and the forward button is unnamed (this tutorial calls it **Next**). | Moderate | Draw every step; name the button. | Open — design gap |
| 13 | UC-INIT-03 says "decides Confirm", the wizard button is **Confirm and apply…**, but the gate sheet's primary control is **Approve**. | Minor | Use one verb, or let the gate sheet label follow the gate (**Confirm plan**). | Open — design gap |
| 13 | A new product has no roles yet, so **Acting as** in the gate sheet has no role to show; the design does not say who owns the Initialize gate. | Moderate | Name the role (or the project creator's alias) that decides Initialize. | Open — design gap |
| 14 | The Forge step has no confirm button in the design; this tutorial calls it **Create repositories**. | Minor | Name it in SCR-INIT-01. | Open — design gap |
| 15 | After initialization the roles of CallSheet are empty; nothing prompts you to set them (SCR-SET-04). | Moderate | Offer **Project settings…** on the done panel. | Open — design gap |

## Screens that worked well

- **Welcome and setup checklist (SCR-SET-01):** one row per prerequisite with the exact command shown before **Run**, so consent is clear and nothing runs unseen.
- **Enable plugin for project (DLG-SET-03):** the diff, the effect note and the **I agree to this change** box say what changes, when, and that you chose it.
- **Initialize wizard and dry run (SCR-INIT-01):** the plan lists repositories, branches and files, warnings first, and the command it makes is visible; nothing is written before you confirm.
- **Gate decision (DLG-GATE-01):** the same sheet you will use for every later decision, with evidence, consequences and your acting role in one place.
