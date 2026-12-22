---
id: SCR-DEL-01
title: Acceptance items
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEL
kind: View
serves: [F-DEL-1]
satisfies: [F-DEL-1.AC1, F-DEL-1.AC2, F-DEL-1.AC3, F-DEL-1.AC4]
uses: [APP-1, PAT-1, PAT-8]
source: [SRC-2#SCR-TEST-01, SRC-2#UC-TEST-04]
hash: 340dad415697
pins: [definition@0.2.0]
---

E1: Accept work item… | the Accept gate | primary; disabled with the open or failed items listed on hover; opens the gate sheet (DLG-GATE-01)
E2: Acceptance list | the work item's acceptance items from `sio items status` | each row has the item, its criterion and its state: open, passed, failed (with the bug), waived (with who and why)
E3: Result controls | Pass, Fail and Waive… for the selected item | Fail asks what was observed and files a bug linked to the item; Waive requires a reason
E4: Open build and run | a hand-off to the build and run view of BuildItOut for this item (SCR-TEST-02) | opens that app on the item (APP-7); when it is not installed, shows the steps and the terminal commands (UXQ-3)
S1: state none: the work item has no acceptance items → "No acceptance items" and the criteria they would come from
S2: state complete: every item passed or waived → Accept work item… is enabled
S3: state stale: a refresh failed → banner with the failed command and Retry (PAT-5)
I1: entry: the card's Accept action in the Release view or the Inbox row "Try F-10"
I2: ⌘↩ opens the gate sheet when enabled; 1, 2 and 3 record Pass, Fail and Waive on the selected row
A1: A row is read as "Test case A3, criterion AC3, failed, bug 58"; result controls are labelled buttons
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Acceptance items — SpecItOut", id: "SCR-DEL-01", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Accept F-10 · Share a sheet by link").font(.title2)
      Pill(text: "3 of 5 passed", tint: "#f08c00")
      Spacer()
      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").ref("F-DEL-1.AC3")
    }
    List {
      Row("TC-A1  Create a link for a sheet", subtitle: "F-10.AC1", detail: "passed")
      Row("TC-A2  Open the link without an account", subtitle: "F-10.AC2", detail: "passed")
      Row("TC-A3  Revoke a link", subtitle: "F-10.AC3", detail: "failed · bug #58").selected()
      Row("TC-A4  Link expires after seven days", subtitle: "F-10.AC4", detail: "open")
      Row("TC-A5  A link shows the latest sheet", subtitle: "F-10.AC5", detail: "waived: ben")
    }.id("E2").ref("F-DEL-1.AC1")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("TC-A3 Revoke a link").font(.headline)
    HStack { IDChip(id: "F-10.AC3"); IDChip(id: "bug #58") }
    Text("1. Create a link. 2. Revoke it. 3. Open the old link.").font(.caption)
    Text("Expected: the page says the link is no longer valid.").font(.caption)
    Text("Observed: the sheet still opens.").font(.caption).foregroundStyle("#e03131")
    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3")
    Button("Open build and run").buttonStyle(.borderedProminent).id("E4")
  }
  .padding(10).frame(width: 290)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["⏺ sio items status --work-item F-10", "  3 of 5 passed · 1 failed · 1 open"])
}
<!-- file: prose.md -->
The product owner's list of what to try for one work item, and the place the Accept decision is taken.
