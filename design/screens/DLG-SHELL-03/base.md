---
id: DLG-SHELL-03
title: Workspace and project context menu
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: Popover
serves: [F-SHELL-3, F-SHELL-2]
satisfies: [F-SHELL-3.AC4, F-SHELL-2.AC1, F-SHELL-2.AC2]
uses: [APP-6, PAT-7]
source: [SRC-2#DLG-SHELL-03, SRC-2#UC-SET-04]
hash: 65dbfec1e1bf
pins: [definition@0.2.0]
---

E1: Workspaces | every workspace on this machine, the current one checked, each with the number of decisions waiting | choosing one switches this window to it at the place last held there (UXR-SHELL-002)
E2: Projects | the projects of the current workspace by kind: definition, design, specification, implementation, prototype | choosing one sets the window's project context; projects this app does not work on are dimmed with "Open in <App>"
E3: Window actions | Open in New Window, Add Projects…, Manage Workspaces… | Open in New Window opens another window on the choice (UC-SHELL-01); the other two open the setup window (SCR-SET-01)
S1: state one workspace: only one exists → the list shows it as plain text with the actions below
S2: state missing project: a project's folder is gone → the row shows "Not found" and Fix setup (DLG-CMN-04)
I1: entry: the context control in the toolbar (SCR-SHELL-01), or Go ▸ Workspace and Project (⌥⌘K)
I2: typing filters the lists; Return chooses; ⌥Return chooses in a new window
A1: Each entry is read as "CallSheet-macOS, implementation, 2 decisions waiting, BuildItOut"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Workspace and project", id: "DLG-SHELL-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  Text("WORKSPACES").font(.caption).foregroundStyle(.secondary)
  List {
    Row("✓ CallSheet", subtitle: "~/Projects/CallSheet", detail: "5").selected()
    Row("Side projects", subtitle: "~/Projects/Side", detail: "2")
  }.id("E1")
  Text("PROJECTS IN CALLSHEET").font(.caption).foregroundStyle(.secondary)
  List {
    Row("CallSheet-Definition", subtitle: "definition 0.4.0", detail: "1")
    Row("CallSheet-Spec", subtitle: "specification 1.2.0")
    Row("CallSheet-macOS", subtitle: "implementation · pin 1.2.0", detail: "Open in BuildItOut")
    Row("ShotList-Prototype", subtitle: "prototype", detail: "Open in VibeItOut")
  }.id("E2")
  Divider()
  VStack(alignment: .leading, spacing: 4) { Text("Open in New Window"); Text("Add Projects…"); Text("Manage Workspaces…") }.id("E3")
}
.padding(12).frame(width: 420)
<!-- file: prose.md -->
The window's context is a workspace and a project. Changing it never changes another window, and each context remembers where the person was.
