---
id: DLG-INIT-03
title: New prototype
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
kind: Sheet
serves: [F-INIT-3]
satisfies: [F-INIT-3.AC1, F-INIT-3.AC2, F-INIT-3.AC3, F-INIT-3.AC4]
uses: [PAT-8]
over: SCR-SHELL-01
source: [SRC-2#UC-INIT-01, SRC-4]
hash: 640326327706
pins: [definition@0.2.0]
---

E1: Name | free text | becomes the repository and project name; unique in the folder
E2: Folder | a folder chosen with the system panel | the repository is made as a folder of this name; the `<name>.docs` worktree is made beside it
E3: Kind, language, platform, template | the same template matching as the Initialize wizard | the template list is limited to those that match the first three choices
E4: Description | a paragraph | required; stored word for word as the prototype's first source SRC-1 (`--description`)
E5: Forge | GitHub account and visibility | Create a GitHub repository (owner, name and visibility shown) or Stay local; without an account the first choice offers Add account
E6: Plan line | the dry run of `vio init` | the repository, worktree and branches; Show full dry run lists every file
E7: Create and open in VibeItOut | the answers | creates the prototype, adds it to the workspace and opens `vibeitout://open` (APP-7); when VibeItOut is not installed the prototype opens read-only here with the command that continues
S1: state empty description: no description → Create is disabled and the field says what it is for
S2: state existing repository: the folder holds a repository → the sheet offers Adopt this repository (`--existing`) if it is clean
I1: entry: File > New Project > Prototype… (⌥⇧⌘N) in SpecItOut; also New prototype in the Workspace manager
<!-- file: mockup.mockitdown -->
import SwiftUI
@Screen(title: "New prototype", id: "DLG-INIT-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("New prototype").font(.title3)
  Form {
    TextField("Name", text: "ShotList-Prototype").id("E1")
    LabeledContent("Folder") { HStack { Text("~/Projects/ShotList-Prototype").font(.callout); Spacer(); Button("Choose…") } }.id("E2")
    Picker("Kind", selection: "app") { Text("app"); Text("library"); Text("cli"); Text("service") }
    HStack { Picker("Language", selection: "swift") { Text("swift") }; Picker("Platform", selection: "macos") { Text("macos") }; Picker("Template", selection: "swift-app") { Text("swift-app") } }.id("E3")
  }
  Text("Describe the idea").font(.headline)
  TextEditor(text: "A shot list for a film shoot: scenes, shots, takes and status. A script supervisor ticks off takes on an iPad on set and sees which shots remain.").frame(height: 90).id("E4").ref("F-INIT-3.AC1")
  Text("Stored word for word as the prototype's first source, SRC-1.").font(.caption).foregroundStyle(.secondary)
  Text("Forge").font(.headline)
  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (bbogovich/ShotList-Prototype, private)"); RadioButton("Stay local") }.id("E5")
  Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary).id("E6").ref("F-INIT-3.AC2")
  HStack { Spacer(); Button("Cancel"); Button("Create and open in VibeItOut").buttonStyle(.borderedProminent).id("E7") }
}
.padding(16)
.frame(width: 600)
<!-- file: prose.md -->
Started from SpecItOut's File menu, this sheet creates a prototype from an idea and hands over to VibeItOut. The description is kept word for word as the prototype's first source.
