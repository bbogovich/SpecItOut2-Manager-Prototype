---
id: SCR-REV-01
title: "Review: change map"
status: active
version: 0.1.0
rev: 0
maturity: draft
area: REV
kind: View
serves: [F-REV-1, F-REV-2]
satisfies: [F-REV-1.AC1, F-REV-1.AC2, F-REV-1.AC4, F-REV-1.AC5]
uses: [PAT-1, PAT-3, PAT-9, APP-2]
source: [SRC-2#SCR-REV-01]
hash: 82d0a10eb94f
pins: [definition@0.2.0]
---

E1: Work items to review | work items with issues at in-review | each row shows the work item chip, its issue count, requirements and age; a work item with unfinished issues is marked 'not ready'
E2: Change map | the review pack of the selected work item | one group per requirement with its title and acceptance criteria, then files, then symbols with added and removed line counts; each node has Open diff, Ask and a read mark
E3: Untraced changes | changes in the pack that trace to no requirement | listed apart with the reason the agent gave; each has Request correction…
E4: Checks | tests, the documents check and the challenger's findings of the work item | each shows pass, fail or missing with a link to its output
E5: Review progress and Approve review… | count of nodes read and the reviewed tree hash | the button is disabled until every node is read and no correction is open; the hover names what is missing; it opens DLG-GATE-01
S1: state no pack: the review-packer has not run → 'No review pack' with Run review-packer (DLG-SESS-01)
S2: state changed: the tree differs from the reviewed hash → banner 'Changed since you read it: 3 files' with Review delta; Approve review… is disabled (UXR-REV-001)
S3: state approved: the review is approved and unmerged → 'Approved at tree 7c1e90a; merge next' with Start sdd-verify
I1: entry: Review in the view picker (⌘3), or the inbox row 'Review work item' (APP-7)
I2: Open diff on a node opens the diff viewer beside the map (SCR-REV-03); the knowledge pack opens as a pane (SCR-REV-02)
I3: Ask opens the comment popover (DLG-CMN-02); Request correction… opens DLG-REV-01
I4: ⌘↩ opens the approval sheet when enabled (DLG-GATE-01); Esc closes it
A1: A node is read as 'Requirement R-CAL-004, 2 files, 5 symbols, read'; read state is text as well as a mark
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Review: change map — BuildItOut", id: "SCR-REV-01", device: .desktop, chrome: "none")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Review", role: "Developer", selection: "CallSheet-macOS") content: {
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("To review").font(.headline)
      List {
        Row("F-12 Call times per department", subtitle: "4 issues in-review · 3 requirements · 1 day").selected()
        Row("F-09 Crew roster import", subtitle: "2 of 5 issues in-review", detail: "not ready")
      }
    }.padding(10).frame(width: 260).id("E1")
    VStack(alignment: .leading, spacing: 8) {
      HStack {
        IDChip(id: "F-12"); Text("Change map").font(.title3)
        Spacer()
        Text("5 of 8 nodes read · tree 7c1e90a").font(.caption).foregroundStyle(.secondary)
        Button("Approve review…").buttonStyle(.borderedProminent)
      }.id("E5")
      HStack(spacing: 10) {
        Label("Tests 42 pass", systemImage: "checkmark.circle")
        Label("Documents check OK", systemImage: "checkmark.circle")
        Label("Challenger: 1 finding", systemImage: "exclamationmark.triangle")
      }.font(.caption).id("E4")
      List {
        Section("R-CAL-004 Call time per department · #40, #41") {
          Row("CallTimeGrid.swift", subtitle: "CallTimeGridView, rowFor(department:) · +96 −4", detail: "Open diff · read")
          Row("CallTime.swift", subtitle: "CallTime, validate() · +41 −0", detail: "Open diff · read")
        }
        Section("R-CAL-006 Call-time grid layout · #41") {
          Row("CallTimeGrid.swift", subtitle: "columnWidths · +22 −6", detail: "Open diff · not read")
        }
        Section("Changes with no requirement") {
          Row("Package.swift", subtitle: "adds target CallSheetCore · build file", detail: "Request correction…")
        }.id("E3")
      }.id("E2")
    }.padding(10).frame(maxWidth: .infinity)
  }
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
<!-- file: prose.md -->
Review once per work item, by requirement, with the code one click away and approval tied to what was read.
