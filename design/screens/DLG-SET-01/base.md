---
id: DLG-SET-01
title: New workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SET
kind: Sheet
serves: [F-SET-2]
satisfies: [F-SET-2.AC1]
over: SCR-SET-02
source: [SRC-2#DLG-SET-01]
hash: 3a93153c36b6
pins: [definition@0.2.0]
---

E1: Name | free text | required and unique among workspaces
E2: Projects folder | a folder chosen with the system panel | optional
E3: Found count | a scan of the chosen folder for `.specitout/sdd.json` | informational; the list itself is chosen next (DLG-SET-02)
E4: Create | name and folder | creates the workspace and, if a folder was chosen, opens Add projects
S1: state name taken: the name exists → Create is disabled and the field says so
I1: entry: New workspace in the Workspace manager; File > New Workspace (⌥⌘N); Return creates, Esc cancels
<!-- file: mockup.mockitdown -->
import SwiftUI
@Screen(title: "New workspace", id: "DLG-SET-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 12) {
  Text("New workspace").font(.title3)
  Form {
    TextField("Name", text: "CallSheet").id("E1")
    LabeledContent("Projects folder") {
      HStack { Text("~/Projects/CallSheet").font(.callout); Spacer(); Button("Choose…") }
    }.id("E2")
  }
  Text("4 projects found below this folder. They are listed for you to choose next.").font(.caption).foregroundStyle(.secondary).id("E3")
  HStack { Spacer(); Button("Cancel"); Button("Create").buttonStyle(.borderedProminent).id("E4") }
}
.padding(16)
.frame(width: 520)
<!-- file: prose.md -->
The smallest sheet of the area: a name and, optionally, the folder that holds the projects.
