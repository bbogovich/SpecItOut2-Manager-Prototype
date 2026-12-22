---
id: DLG-COR-01
title: Diagnosis
status: active
version: 0.1.0
rev: 0
maturity: draft
area: COR
kind: Sheet
serves: [F-COR-1]
satisfies: [F-COR-1.AC2, F-COR-1.AC3]
uses: [PAT-1, PAT-4, APP-2]
source: [SRC-2#DLG-COR-01]
over: SCR-COR-01
hash: f75353f7839f
pins: [definition@0.2.0]
---

E1: Layer at fault | five choices: code, specification, architecture, design, definition | exactly one; a layer the project has no tier for is disabled with the reason
E2: Analysis | a text field, with Suggest | Suggest has an agent draft layer and analysis, marked as a draft
E3: Requirements | a picker of requirements the bug violates or exposes | at least one is required; chosen ones are chips
E4: Record diagnosis | the primary button | for code adds the analysis and sets diagnosed; for another layer adds the analysis and leaves the bug at triage for the correction
S1: state changed: the bug's label changed meanwhile → the sheet shows the other diagnosis and asks whether to replace it
I1: entry: Diagnose… on a bug at triage (SCR-COR-01); ⌘↩ records when enabled; Esc cancels and keeps the draft
A1: The sheet is read as 'Diagnose bug 58, layer at fault'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Diagnosis — BuildItOut", id: "DLG-COR-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Diagnose").font(.headline); IDChip(id: "#58") }
  VStack(alignment: .leading, spacing: 4) {
    Text("Layer at fault").font(.subheadline)
    RadioGroup("Layer", selection: "code") {
      RadioButton("Code: the specification is right and the code is wrong")
      RadioButton("Specification: the requirement is wrong or missing")
      RadioButton("Architecture")
      RadioButton("Design")
      RadioButton("Definition")
    }
  }.id("E1")
  VStack(alignment: .leading, spacing: 4) {
    HStack { Text("Analysis").font(.subheadline); Spacer(); Button("Suggest", systemImage: "sparkles") }
    TextField("Analysis", text: "CallTimeGrid.rowFor(department:) drops a nil call time when the show is decoded; R-CAL-004 requires a call time to survive reopening.").frame(height: 64)
  }.id("E2")
  VStack(alignment: .leading, spacing: 4) {
    Text("Requirements involved").font(.subheadline)
    HStack { IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Button("Add…") }
  }.id("E3")
  HStack {
    Spacer()
    Button("Cancel")
    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4")
  }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
Naming the layer comes before any fix.
