---
id: SCR-INIT-01
title: Initialize wizard and dry run
status: active
version: 0.1.0
rev: 0
maturity: draft
area: INIT
kind: Window
serves: [F-INIT-1, F-INIT-2]
satisfies: [F-INIT-1.AC1, F-INIT-1.AC2, F-INIT-1.AC3, F-INIT-1.AC4, F-INIT-1.AC5, F-INIT-1.AC6, F-INIT-2.AC1, F-INIT-2.AC2]
uses: [PAT-1, PAT-5]
source: [SRC-2#SCR-INIT-01]
hash: 6a35b4c3c3ee
pins: [definition@0.2.0]
---

E1: Steps | the wizard's steps: Product and layout, Kind language platform template, Design tier, Plan, Forge | a checkmark for answered steps; click a done step to go back
E2: Answers | name, folder, layout (federated, consolidated, standalone), design tier (yes, no, automatic), implementation kind, language, platform, template | the matching templates are listed with the reason each matches; the command that the answers make is shown below
E3: Plan | the dry run of `sio init` | repositories as groups with branches and the files to be created; warnings first; a warning that is an error disables Confirm
E4: Back | the previous step | recomputes the plan after the answers change
E5: Confirm and apply… | the plan | opens the gate sheet with the plan as evidence (DLG-GATE-01); after the decision the apply runs and shows each repository as it is created
S1: state computing: the dry run is running → the Plan shows a spinner
S2: state error in plan: the dry run reports an error → the Plan shows it in red and Confirm is disabled
S3: state applying: the apply runs → progress per repository; Cancel stops after the current repository and lists what exists
S4: state failed: a step failed → what was created and what not, Retry from this step and Show log (DLG-CMN-04)
S5: state done: all created → 'CallSheet is ready' with Open definition, Open the implementation project and Close; the forge step follows (UC-SET-05)
I1: entry: File > New Product…, Initialize… in the Workspace manager, or New Implementation Project (UC-INIT-02)
I2: Return advances; Esc asks before closing if answers were typed
A1: Each plan group is a labelled list: 'CallSheet-Spec, 2 files, branches main and issues'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Initialize wizard and dry run", id: "SCR-INIT-01", device: .fit, chrome: "none")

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
  .padding(14).frame(width: 230).id("E1")
  Divider()
  VStack(alignment: .leading, spacing: 10) {
    Text("Plan: nothing is written until you confirm").font(.title3)
    Form {
      LabeledContent("Product") { Text("CallSheet") }
      LabeledContent("Layout") { Picker("Layout", selection: "federated") { Text("federated") } }
      LabeledContent("Design tier") { Picker("Design", selection: "yes") { Text("yes") } }
      LabeledContent("Implementation") { Text("app · swift · macos · template swift-app") }
    }
    .id("E2").ref("F-INIT-1.AC3")
    Text("sio init --name CallSheet --layout federated --dir ~/Projects/CallSheet --design yes --impl-kind app --lang swift --platform macos --template swift-app").font(.caption).monospaced().foregroundStyle(.secondary)
    Banner(title: "1 warning", message: "~/Projects/CallSheet exists and is empty; it will be used.")
    List {
      PlanRepo(name: "CallSheet-Definition", branches: "main · docs · issues", files: [".specitout/sdd.json", ".specitout/docs.json", "definition/areas.md", "site.yml"])
      PlanRepo(name: "CallSheet-Design", branches: "main · issues", files: [".specitout/sdd.json", "design/areas.md"])
      PlanRepo(name: "CallSheet-Spec", branches: "main · issues", files: [".specitout/sdd.json", "specification/areas.md"])
      PlanRepo(name: "CallSheet-macOS", branches: "main · issues", files: [".specitout/sdd.json", "Package.swift", ".claude/settings.json"])
    }
    .frame(height: 220).id("E3").ref("F-INIT-1.AC2")
    HStack {
      Text("4 repositories · 14 files · 7 branches").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Back").id("E4")
      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").ref("F-INIT-1.AC1")
    }
  }
  .padding(14).frame(width: 650)
}
.frame(width: 880)
<!-- file: prose.md -->
One window for initializing a product or an implementation project: answers on the left steps, the dry run as the plan, and the confirmation as a gate. Nothing is written before the person confirms.
