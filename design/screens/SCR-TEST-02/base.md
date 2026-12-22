---
id: SCR-TEST-02
title: Item run
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TEST
kind: View
serves: [F-TEST-1, F-TEST-2]
satisfies: [F-TEST-1.AC1, F-TEST-1.AC2]
uses: [PAT-2, PAT-4, APP-2]
source: [SRC-2#SCR-TEST-02]
hash: 70c228d876fb
pins: [definition@0.2.0]
---

E1: Item header | the verification item: ID, title, work item, requirement, test case and state | the build under test is shown with its commit
E2: Steps | the item's numbered steps | each can be ticked as done; ticks are kept as a local draft
E3: Expected and observed | the item's expected result and the person's observed text | observed is a text field; both are recorded with the result
E4: Evidence | files attached to this run | drop files, paste screenshots; each shows name, size and a preview; a failed item shows the evidence of earlier runs separately
E5: Result | Pass, Fail and Skip | Pass needs observed text and evidence; Pass on a failed item needs new evidence; Fail opens the bug sheet (DLG-TEST-01)
S1: state no build: no build of the work item is available → banner with how to build it; the item is Blocked
S2: state replaced: the item was replaced while open → banner with the new item (PAT-9)
I1: entry: Return on an item in Test items (SCR-TEST-01), or the inbox row 'Run item' (APP-7)
I2: ⌘↩ records the chosen result; Run with agent starts the tester agent for items that are not manual-only (DLG-SESS-01)
A1: Steps are read as 'Step 3 of 5, open the call-time grid, not done'; Pass and Fail state their enabling condition when disabled
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Item run — BuildItOut", id: "SCR-TEST-02", device: .desktop, chrome: "none")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Verify", role: "QA Tester", selection: "CallSheet-macOS") content: {
  VStack(alignment: .leading, spacing: 10) {
    VStack(alignment: .leading, spacing: 4) {
      HStack { IDChip(id: "V-7"); Text("Call time shown per department").font(.title3); Pill(text: "open", tint: "#868e96") }
      HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "TC-CAL-004.2"); Text("Build 0.9.2 · commit 7c1e90a").font(.caption).foregroundStyle(.secondary) }
    }.id("E1")
    VStack(alignment: .leading, spacing: 4) {
      Text("Steps").font(.headline)
      Checkbox("1  Open CallSheet and the sample show 'Harbor Lights'", isOn: true)
      Checkbox("2  Open the call-time grid", isOn: true)
      Checkbox("3  Enter 07:30 for Camera and 09:00 for Grip")
      Checkbox("4  Close and reopen the show")
      Checkbox("5  Read the call time of each department")
    }.id("E2")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Expected").font(.headline)
        Text("Camera 07:30, Grip 09:00, other departments unchanged.").font(.callout)
      }.frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 4) {
        Text("Observed").font(.headline)
        TextField("What happened", text: "Grip shows 09:00, Camera is blank after reopening.")
      }.frame(maxWidth: .infinity)
    }.id("E3")
    VStack(alignment: .leading, spacing: 4) {
      Text("Evidence").font(.headline)
      HStack { Chip("reopen-camera-blank.png · 212 KB"); Chip("run-0412.log · 4 KB") }
      Text("Drop files here or paste a screenshot").font(.caption).foregroundStyle(.secondary).padding(8).border(.separator).cornerRadius(6)
    }.id("E4")
    HStack(spacing: 8) {
      Button("Pass")
      Button("Fail and file bug…").buttonStyle(.borderedProminent)
      Button("Skip")
      Spacer()
      Button("Run with agent", systemImage: "sparkles")
    }.id("E5")
  }.padding(14)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
<!-- file: prose.md -->
A tester's page: steps in, observation and evidence out, one decision.
