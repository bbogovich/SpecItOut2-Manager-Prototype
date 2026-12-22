---
id: DLG-SET-03
title: Enable plugin for project
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-2]
satisfies: [F-SET-2.AC4, F-SET-2.AC5]
uses: [PAT-5]
over: SCR-SET-02
source: [SRC-2#DLG-SET-03]
hash: e1619c9f9273
pins: [definition@0.2.0]
---

E1: Finding | the project's `kind` and its `enabledPlugins` | names the plugin required and what is enabled now
E2: Change | the exact diff to `.claude/settings.json`, and to `~/.claude/settings.json` when a plugin is enabled at user level | read-only; the user-level part has its own tick box
E3: Effect note | the project's running sessions | says the change takes effect in a new session; running sessions are listed
E4: Agreement | a tick box | Apply stays disabled until it is ticked
E5: Apply | the diff | writes the file(s); declining leaves them untouched
S1: state mixed kind: `kind` mixes prototype with another kind → no change is offered; the sheet explains why
S2: state write failed: the file cannot be written → the error with Show file (DLG-CMN-04)
I1: entry: the Fix plugin button in the Workspace manager, Add projects or the sidebar; Esc cancels
<!-- file: mockup.mockitdown -->
import SwiftUI
@Screen(title: "Enable plugin for project", id: "DLG-SET-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Enable the right plugin for RunOfShow-Prototype").font(.title3)
  VStack(alignment: .leading, spacing: 3) {
    Text("This project is a prototype (kind: prototype), so it must use vibeitout@specitout-plugins and not specitout@specitout-plugins.").font(.callout)
    Text("Today it enables: specitout@specitout-plugins.").font(.caption).foregroundStyle(.secondary)
  }
  .id("E1")
  Text("Change to .claude/settings.json").font(.headline)
  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }").id("E2").ref("F-SET-2.AC5")
  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary).id("E3")
  Checkbox("I agree to this change", isOn: true).id("E4")
  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5") }
}
.padding(16)
.frame(width: 560)
<!-- file: prose.md -->
The consent sheet for changing plugin settings. It shows the exact diff and says when the change takes effect; nothing is written before the person agrees.
