---
id: SCR-SET-02
title: Workspace manager
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Window
serves: [F-SET-2]
satisfies: [F-SET-2.AC1, F-SET-2.AC3, F-SET-2.AC4, F-SET-2.AC6]
source: [SRC-2#SCR-SET-02]
hash: 5809df2a3f93
pins: [definition@0.2.0]
---

E1: Workspace list | the suite's shared workspace store | one row per workspace with its project count; selecting one shows its projects; the same list is shown by every app
E2: Project list | the projects of the selected workspace, each read from `sdd.json` | a row shows name, a kind pill (definition, design, specification, implementation, prototype), the plugin state and, when flagged, a red Fix plugin… button that opens the enable sheet (DLG-SET-03)
E3: New workspace | the name and folder | opens the New workspace sheet (DLG-SET-01)
E4: Add projects and Initialize | a folder, or the wizard | Add projects opens DLG-SET-02; Initialize opens the wizard (SCR-INIT-01)
E5: Remove from workspace | the selected project | asks for confirmation (DLG-CMN-03); the repository is not touched
S1: state empty: no workspace → 'No workspace yet' with New workspace and Add projects
S2: state flagged: a project has a plugin flag → its row shows the flag and the sidebar shows a badge on the project
S3: state missing folder: a project's folder no longer exists → the row is dimmed with 'Folder not found' and Locate… and Remove
I1: entry: Window > Workspace manager (⌥⌘W) and File > Manage Workspaces; opens after the setup checklist
I2: double-click a project opens it in the app that owns its kind (APP-7); Project settings… opens the sheet (SCR-SET-04)
A1: Rows are read as 'CallSheet-macOS, implementation, plugin ok'; the flag is a button with the label 'Fix plugin for RunOfShow-Prototype'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Workspace manager", id: "SCR-SET-02", device: .fit, chrome: "none")

struct ProjRow: View {
  var name: String
  var kind: String
  var tint: String = "#1c7ed6"
  var plugin: String = "specitout ✓"
  var flag: String = ""
  var body: some View {
    HStack(spacing: 8) {
      Label(name, systemImage: kind == "prototype" ? "bolt.horizontal" : "folder")
      Spacer()
      Pill(text: kind, tint: tint)
      Text(plugin).font(.caption).foregroundStyle(.secondary).frame(width: 110)
      if flag != "" { Button(flag).foregroundStyle("#e03131") } else { Text("").frame(width: 90) }
    }
    .padding(.vertical, 3)
  }
}

HStack(alignment: .top, spacing: 0) {
  VStack(alignment: .leading, spacing: 8) {
    Text("Workspaces").font(.headline)
    List(selection: "CallSheet") {
      Label("CallSheet", systemImage: "square.stack").badge(5)
      Label("Side projects", systemImage: "square.stack").badge(2)
    }
    .id("E1")
    .ref("F-SET-2.AC1")
    HStack { Button("New workspace…", systemImage: "plus").id("E3"); Spacer(); Button("Close") }
  }
  .padding(12).frame(width: 240)
  Divider()
  VStack(alignment: .leading, spacing: 8) {
    HStack {
      Text("CallSheet").font(.title3)
      Text("~/Projects/CallSheet · opened by SpecItOut, BuildItOut, MockItOut").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Add projects…", systemImage: "folder.badge.plus").id("E4")
      Button("Initialize…", systemImage: "wand.and.stars")
    }
    List {
      ProjRow(name: "CallSheet-Definition", kind: "definition")
      ProjRow(name: "CallSheet-Spec", kind: "specification")
      ProjRow(name: "CallSheet-macOS", kind: "implementation", tint: "#0c8599").selected()
      ProjRow(name: "ShotList-Prototype", kind: "prototype", tint: "#7048e8", plugin: "vibeitout ✓")
      ProjRow(name: "RunOfShow-Prototype", kind: "prototype", tint: "#7048e8", plugin: "specitout ✗", flag: "Fix plugin…")
    }
    .id("E2")
    .ref("F-SET-2.AC4")
    HStack {
      Text("CallSheet-macOS · pin: CallSheet-Spec 1.2.0 · forge: github bbogovich/CallSheet-macOS").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Project settings…")
      Button("Remove from workspace").id("E5")
    }
  }
  .padding(12).frame(width: 640)
}
.frame(width: 900)
<!-- file: prose.md -->
Lists the workspaces of this person and the projects of the selected one. It is where a project is added, removed or found to carry the wrong plugin. Every app of the suite reads the same list.
