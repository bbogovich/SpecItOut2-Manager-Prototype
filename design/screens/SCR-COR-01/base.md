---
id: SCR-COR-01
title: Bug triage and diagnosis
status: active
version: 0.1.0
rev: 0
maturity: draft
area: COR
kind: View
serves: [F-COR-1, F-COR-2, F-TEST-2]
satisfies: [F-COR-1.AC1, F-COR-1.AC2, F-COR-1.AC3, F-COR-2.AC1]
uses: [PAT-4, PAT-9, APP-2]
source: [SRC-2#SCR-COR-01]
hash: 2403a5640a57
pins: [definition@0.2.0]
---

E1: Bug list | bugs of the project grouped by label: triage, diagnosed, spec-gap, ready | row shows number, title, priority, age and the item that found it; the bug that needs the person is first
E2: Bug detail | the bug's report, evidence and inherited trace | trace chips open the item, requirement and test case; the evidence opens full size
E3: Triage controls | priority and work item of the selected bug | Confirm and Reject…; a bug found outside any item may keep the work item empty
E4: Diagnosis | the recorded layer, analysis and requirements, or an empty state | shows layer pill and the correction chip when one was filed
E5: Next action | derived from the bug's label | Triage with agent, Diagnose…, Raise correction…, Make ready or Approve fix…
S1: state empty: no open bugs → 'No bugs to triage'
S2: state spec-gap: the bug waits for a correction → E4 shows the correction and its state; the next action is 'Waiting for correction'
I1: entry: Bugs in the view picker (⌘5), or the inbox row 'Triage bug' (APP-7)
I2: Diagnose… opens DLG-COR-01; Approve fix… opens DLG-GATE-01
A1: A row is read as 'Bug 58, call times are lost after midnight, high, triage, found by item V-7'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Bug triage and diagnosis — BuildItOut", id: "SCR-COR-01", device: .desktop, chrome: "none")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Bugs", role: "Developer", selection: "CallSheet-macOS") content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Bugs").font(.headline)
      List {
        Section("triage · 2") {
          Row("#58 Camera call time blank after reopen", subtitle: "high · found by V-7 · 3 h").selected()
          Row("#62 Crew photo upload fails", subtitle: "medium · exploratory · 1 day")
        }
        Section("diagnosed · 1") { Row("#55 Roster import drops last row", subtitle: "high · code") }
        Section("spec-gap · 1") { Row("#49 Overtime rule ambiguous", subtitle: "medium · specification") }
      }
    }.padding(10).frame(width: 300).id("E1")
    VStack(alignment: .leading, spacing: 8) {
      HStack { IDChip(id: "#58"); Text("Camera call time blank after reopen").font(.title3); Pill(text: "triage", tint: "#868e96") }
      HStack { IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2") }
      Text("Entering 07:30 for Camera and reopening the show leaves the Camera call time blank. Grip keeps 09:00.").font(.callout)
      HStack { Chip("reopen-camera-blank.png"); Chip("run-0412.log") }
    }.padding(10).frame(maxWidth: .infinity).id("E2")
  }
} inspector: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Triage").font(.headline)
      LabeledContent("Priority", value: "high")
      LabeledContent("Work item", value: "F-12")
      HStack { Button("Confirm").buttonStyle(.borderedProminent); Button("Reject…"); Button("Triage with agent") }
    }.id("E3")
    VStack(alignment: .leading, spacing: 4) {
      Text("Diagnosis").font(.headline)
      Text("None yet.").font(.caption).foregroundStyle(.secondary)
    }.id("E4")
    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5")
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
<!-- file: prose.md -->
The developer's bug desk: triage, name the layer, and keep the trace to the end.
