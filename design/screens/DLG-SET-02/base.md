---
id: DLG-SET-02
title: Add projects
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-2]
satisfies: [F-SET-2.AC2, F-SET-2.AC3, F-SET-2.AC4]
over: SCR-SET-02
source: [SRC-2#DLG-SET-02]
hash: 712b615aa60d
pins: [definition@0.2.0]
---

E1: Folder | the folder to scan, four levels deep | Choose another folder… and Rescan; dropping a folder onto the sheet scans it
E2: Scan result | every repository with `.specitout/sdd.json` | a table: tick box, name, kind, plugin state, pin; unreadable manifests are listed with the reason and cannot be ticked; repositories already in the workspace are ticked and disabled
E3: Fix… | the selected rows that carry a plugin flag | opens Enable plugin for project (DLG-SET-03)
E4: Add | the ticked rows | adds them to the workspace and closes the sheet
S1: state empty: nothing found → 'No SpecItOut projects below this folder' with Choose another folder… and Initialize…
S2: state scanning: the scan runs → rows appear as found
I1: entry: Add projects in the Workspace manager, after New workspace, or a folder dropped on the sidebar
A1: A row is read as 'RunOfShow-Prototype, prototype, wrong plugin'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Add projects", id: "DLG-SET-02", device: .fit, chrome: "none")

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
  HStack { Text("~/Projects").font(.callout); Spacer(); Button("Choose another folder…"); Button("Rescan", systemImage: "arrow.clockwise") }.id("E1")
  Text("Found 5 repositories with .specitout/sdd.json").font(.caption).foregroundStyle(.secondary)
  List {
    FoundRow(name: "CallSheet-Definition", kind: "definition", plugin: "specitout ok")
    FoundRow(name: "CallSheet-Spec", kind: "specification", plugin: "specitout ok", pin: "pin: Definition 0.4.0")
    FoundRow(name: "CallSheet-macOS", kind: "implementation", plugin: "specitout ok", pin: "pin: Spec 1.2.0")
    FoundRow(name: "ShotList-Prototype", kind: "prototype", plugin: "vibeitout ok")
    FoundRow(name: "RunOfShow-Prototype", kind: "prototype", plugin: "wrong plugin", tint: "#e03131", pin: "enables specitout")
  }
  .frame(height: 210)
  .id("E2")
  .ref("F-SET-2.AC2")
  HStack {
    Text("1 project needs its plugin fixed.").font(.caption).foregroundStyle("#e03131")
    Button("Fix…").id("E3")
    Spacer()
    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4")
  }
}
.padding(16)
.frame(width: 700)
<!-- file: prose.md -->
Shows what a scan found so the person chooses, not the app. Plugin state is part of each row because it decides whether the project can be worked on once added.
