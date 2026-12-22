---
id: DLG-SESS-01
title: Start agent session
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
kind: Sheet
serves: [F-SESS-1, F-SESS-4]
satisfies: [F-SESS-1.AC3, F-SESS-1.AC4, F-SESS-4.AC1, F-SESS-4.AC3]
uses: [APP-6]
over: SCR-SESS-01
source: [SRC-8#role-sessions, SRC-8#hand-off, SRC-2#DLG-IMPL-03]
hash: aeca3829a791
pins: [definition@0.2.0]
---

E1: Item | the issue, feature or annotation batch the work is on | read-only chip and title; none when the person starts a free session
E2: Skill or agent | the plugin skills the item's stage allows | defaults to the stage's skill; changing it rewrites the prompt
E3: Project folder | the project's path from the workspace | read-only; never the home folder (UC-SESS-01 X3)
E4: Permission mode | ask, accept edits, plan | defaults per role (reviewer: ask, edits blocked; implementer: the person's last choice for the project); "bypass" is not offered
E5: Model | the delegation models of `~/.claude/specitout.json` | defaults to the model configured for the agent
E6: Trust and plugin check | `hasTrustDialogAccepted` of the folder (read only) and the project's `.claude/settings.json` | trusted and the right plugin → ticks; not trusted → "Claude will ask you in the terminal"; wrong plugin → red text with the exact settings change and Start disabled
E7: Review prompt | the prompt file that will be written | opens it read-only beside the sheet
E8: Start | the choices above | writes the prompt file, starts the session, closes the sheet, opens the dock on it
S1: state wrong plugin: none, the other, or both plugins enabled → Start is disabled and the settings change is shown (DLG-CMN-04 for the failure to read)
S2: state untrusted: the folder is not yet trusted → Start is allowed; the session will wait for the person (FL-SESS-01)
S3: state running: a session for the same item is already running → "Already running" with Show instead of Start
I1: entry: Start agent… on an item in any app; Start agent session in the sidebar; Ask agent to draft… (UC-DOC-04)
I2: ⌘↩ starts; Esc closes without starting
A1: Fields are labelled; the check result is read as text, not colour
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Start agent session", id: "DLG-SESS-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Start agent session").font(.title3).bold()
  HStack { Text("Item").frame(width: 110); IDChip(id: "#41"); Text("Add call-time grid to the CallSheet view").font(.callout) }.id("E1")
  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }; Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }.id("E2")
  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }.id("E3")
  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") } }.id("E4")
  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") } }.id("E5")
  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }.id("E6")
  Button("Review prompt…", systemImage: "doc.text").id("E7")
  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).id("E8") }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
Starting an agent means choosing what it does, where it runs and how far it may go, and seeing that the folder and plugin are in order before it begins.
