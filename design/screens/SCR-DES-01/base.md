---
id: SCR-DES-01
title: Feature design workspace
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DES
kind: View
serves: [F-DES-1, F-DES-3]
satisfies: [F-DES-1.AC1, F-DES-1.AC2, F-DES-1.AC3, F-DES-1.AC4, F-DES-3.AC1]
uses: [APP-4, APP-6, PAT-3]
source: [SRC-2#SCR-DES-01, SRC-6#s11]
hash: 0dc89078dd8c
pins: [definition@0.2.0]
---

E1: Features | features of the definition with the count of designs and pending issues | one feature selected at a time; a suspect badge when a design is suspect
E2: Criteria | the selected feature's acceptance criteria | read-only
E3: Designs | the feature's design items with maturity and version | a draft shows the owner; Compare opens SCR-DES-02; double-click opens the Canvas view
E4: Pending issues | design issues at ready for the feature | click opens the issue; New design… files a new one (DLG-DES-01)
E5: Item inspector | the selected design, its draft state, and the three ways to open it | Open on the canvas, Prompt or Source; Compare with current
S1: state suspect: a design cites a changed item → a mark with the item and Confirm or Revise (DLG-TRC-01)
S2: state draft by another session: → the owner is named; the item opens read-only (PAT-2)
I1: entry: ⌘1, the item's deep link `mockitout://open?project=…&id=…&issue=…` or Open in MockItOut (DLG-DES-02)
I2: Edits are drafts; Submit change records a change on the issue (`sio change start|record|apply`)
A1: Designs are read as "Screen SCR-CALL-02, draft by you"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Feature design workspace", id: "SCR-DES-01", device: .desktop, chrome: "none")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Features", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  HStack(alignment: .top, spacing: 12) {
    VStack(alignment: .leading, spacing: 6) {
      Text("Features").font(.headline)
      List {
        Row("F-12 Call times per department", subtitle: "2 designs · 1 pending").selected()
        Row("F-14 Crew availability", subtitle: "1 design · suspect")
        Row("F-15 Shot list import", subtitle: "no design yet")
      }
    }
    .frame(width: 260).id("E1")
    VStack(alignment: .leading, spacing: 8) {
      HStack { Text("F-12 Call times per department").font(.title3); Spacer(); Button("New design…", systemImage: "plus") }
      Text("Acceptance criteria").font(.caption).foregroundStyle(.secondary)
      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).id("E2")
      Text("Designs").font(.headline)
      List {
        Row("SCR-CALL-01 Call time editor", subtitle: "approved · 0.3.1")
        Row("SCR-CALL-02 Department list", subtitle: "draft by you · compare").selected()
      }
      .id("E3")
      Text("Pending design issues").font(.headline)
      Row("#57 Show affected crew when a call time changes", subtitle: "ready · ux-designer agent")
        .id("E4")
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("SCR-CALL-02").font(.headline)
    Pill(text: "draft", tint: "#f08c00")
    Text("Open in Canvas, Prompt or Source").font(.caption)
    Button("Open on the canvas").buttonStyle(.borderedProminent)
    Button("Compare with current")
  }
  .padding(10).frame(width: 260).id("E5")
} terminal: {
  AgentDock(tabs: ["ux-designer · #57", "Terminal"], lines: ["⏺ drafting SCR-CALL-02 from #57", "⏺ mockitdown check → 0 errors"])
}
<!-- file: prose.md -->
The feature's criteria, designs and pending issues together, with a way into each design.
