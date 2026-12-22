---
id: SCR-SET-03
title: Settings
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Window
serves: [F-SET-5, F-SET-3]
satisfies: [F-SET-5.AC2, F-SET-5.AC3, F-SET-5.AC4, F-SET-5.AC5, F-SET-5.AC6, F-SET-3.AC1, F-SET-3.AC3]
source: [SRC-2#SCR-SET-03]
hash: 6487f92257bc
pins: [definition@0.2.0]
---

E1: Tabs | General, Accounts and forges, Agents and models, Notifications, Terminal, Pricing | one pane per tab; Process policy and Organization are panes reached from General (SCR-SET-05, SCR-SET-06)
E2: Agent hosts | the agent CLIs found on this Mac with versions | one row each with the command, the default marker and the number of projects using it; a missing host shows How to install
E3: Project host and start folder | each project of the workspace | a host picker, the folder in which sessions start (always the project folder or `~/.specitout`, never the home folder) and a trust state; 'waiting for you' means the agent CLI is showing its trust prompt in the terminal and the app sends nothing (UXR-SET-002)
E4: Models and delegation | `sio config show` and `sio-delegate list` | a model picker per agent and a Delegated toggle per function; the model list is what the host offers
E5: Apply | the changed rows | writes the changes through `sio config` and `sio-delegate`; Revert discards them; General, Notifications and Terminal apply at once
S1: state host missing: no agent CLI → the tab shows how to install one and links to the setup checklist (SCR-SET-01)
S2: state trust wait: a project folder is not trusted yet → the project row shows 'waiting for you' and Show terminal
S3: state unsaved: a row was changed → Apply is enabled and the tab title shows a dot
I1: entry: ⌘, in any app; the Settings window is shared by the suite and opens on the last tab used
I2: the Accounts and forges tab lists accounts (host, alias, 'Keychain') with Add account, Verify, Replace token and the projects each serves; the token field is secure and never shown again (UC-SET-05)
I3: the Pricing tab lists models with USD per million tokens for input and output (UC-SET-15)
A1: The tabs are a tab view reachable with ⌘1 to ⌘6 in this window; every picker has a label read with its value
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Settings — Agents and models", id: "SCR-SET-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 12) {
  Picker("Tab", selection: "Agents and models") {
    Text("General"); Text("Accounts and forges"); Text("Agents and models"); Text("Notifications"); Text("Terminal"); Text("Pricing")
  }.pickerStyle(.segmented).id("E1")
  Text("Agent hosts").font(.headline)
  List {
    HStack { Text("Claude Code 2.4").frame(width: 180, alignment: .leading); Text("claude").font(.caption).monospaced().frame(width: 120, alignment: .leading); Pill(text: "default", tint: "#2f9e44"); Spacer(); Text("3 projects").font(.caption).foregroundStyle(.secondary) }
    HStack { Text("Qwen Code 0.9").frame(width: 180, alignment: .leading); Text("qwen").font(.caption).monospaced().frame(width: 120, alignment: .leading); Spacer(); Text("0 projects").font(.caption).foregroundStyle(.secondary) }
    HStack { Text("OpenCode").frame(width: 180, alignment: .leading); Text("not found").font(.caption).foregroundStyle("#e03131"); Spacer(); Button("How to install") }
  }
  .frame(height: 90).id("E2")
  Text("Project host and start folder").font(.headline)
  Form {
    LabeledContent("CallSheet-macOS") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }; Text("starts in ~/Projects/CallSheet/CallSheet-macOS").font(.caption).foregroundStyle(.secondary); Pill(text: "trusted", tint: "#2f9e44") } }
    LabeledContent("ShotList-Prototype") { HStack { Picker("Host", selection: "Claude Code") { Text("Claude Code") }; Text("starts in ~/Projects/ShotList-Prototype").font(.caption).foregroundStyle(.secondary); Pill(text: "waiting for you", tint: "#f08c00") } }
  }
  .id("E3").ref("F-SET-5.AC2")
  Text("Models and delegation").font(.headline)
  List {
    HStack { Text("implementer").frame(width: 160, alignment: .leading); Picker("Model", selection: "sonnet") { Text("sonnet") }; Spacer(); Toggle("Delegated", isOn: false) }
    HStack { Text("issue-reviewer").frame(width: 160, alignment: .leading); Picker("Model", selection: "opus") { Text("opus") }; Spacer(); Toggle("Delegated", isOn: true) }
    HStack { Text("vault-scribe").frame(width: 160, alignment: .leading); Picker("Model", selection: "haiku") { Text("haiku") }; Spacer(); Toggle("Delegated", isOn: true) }
  }
  .frame(height: 120).id("E4").ref("F-SET-5.AC3")
  HStack { Text("Sessions never start in your home folder.").font(.caption).foregroundStyle(.secondary); Spacer(); Button("Revert"); Button("Apply").buttonStyle(.borderedProminent).id("E5") }
}
.padding(16)
.frame(width: 780)
<!-- file: prose.md -->
The settings window of the whole suite. The Agents and models tab is drawn: hosts, the folder in which each project's sessions start and whether the agent CLI trusts it, models per agent, and delegation. The other tabs follow the same row pattern.
