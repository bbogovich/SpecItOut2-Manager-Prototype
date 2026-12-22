---
id: DLG-TEST-01
title: File bug
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TEST
kind: Sheet
serves: [F-TEST-2]
satisfies: [F-TEST-2.AC1, F-TEST-2.AC2, F-TEST-2.AC3]
uses: [PAT-1, PAT-4, APP-2]
source: [SRC-2#DLG-TEST-01]
over: SCR-TEST-02
hash: d4da92e41376
pins: [definition@0.2.0]
---

E1: Title and priority | prefilled from the item and the first line of the observation | editable
E2: Report | steps, expected and observed results | prefilled from the item and the run; editable
E3: Inherited references | item, work item, requirement, test case and build | chips, not editable; absent for an exploratory bug
E4: Evidence | the run's evidence | each file can be unticked
E5: File bug | the primary button | records the failed result and files the bug at triage in one step
S1: state existing: an open bug exists for the item → the sheet offers 'Add to #58' instead
I1: entry: Fail and file bug… in the run view (SCR-TEST-02), or File bug in Verify without an item; ⌘↩ files; Esc cancels
A1: The sheet is read as 'File bug from item V-7, requirement R-CAL-004'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "File bug — BuildItOut", id: "DLG-TEST-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("File bug from item V-7").font(.headline)
  HStack(spacing: 8) {
    TextField("Title", text: "Camera call time blank after reopening the show").frame(maxWidth: .infinity)
    Picker("Priority", selection: "high") { Text("critical"); Text("high"); Text("medium"); Text("low") }
  }.id("E1")
  VStack(alignment: .leading, spacing: 4) {
    Text("Report").font(.subheadline)
    Text("Steps: 1 Open the sample show. 2 Enter 07:30 for Camera and 09:00 for Grip. 3 Close and reopen.").font(.caption)
    Text("Expected: Camera 07:30, Grip 09:00.   Observed: Grip shows 09:00, Camera is blank.").font(.caption)
  }.padding(8).border(.separator).cornerRadius(6).id("E2")
  HStack(spacing: 6) {
    Text("Inherits").font(.caption).foregroundStyle(.secondary)
    IDChip(id: "V-7"); IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("build 0.9.2").font(.caption)
  }.id("E3")
  VStack(alignment: .leading, spacing: 4) {
    Checkbox("reopen-camera-blank.png · 212 KB", isOn: true)
    Checkbox("run-0412.log · 4 KB", isOn: true)
  }.id("E4")
  HStack {
    Text("Lands at triage for the Developer").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel")
    Button("File bug").buttonStyle(.borderedProminent).id("E5")
  }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
The bug is written by the tester once and carries its trace.
