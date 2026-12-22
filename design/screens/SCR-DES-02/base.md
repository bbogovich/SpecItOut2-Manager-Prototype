---
id: SCR-DES-02
title: Revision compare
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DES
kind: View
serves: [F-DES-2]
satisfies: [F-DES-2.AC1, F-DES-2.AC2, F-DES-2.AC3, F-DES-2.AC4]
uses: [APP-4, PAT-3, PAT-9]
source: [SRC-2#SCR-DES-02]
hash: d1ba4e599c29
pins: [definition@0.2.0]
---

E1: Mode | side by side, overlay or text difference | one at a time; the choice is remembered
E2: Compared designs | the current and the proposed design rendered from mockitdown | changed elements are marked; selecting one shows its clauses
E3: Base moved | notice that the current design changed after the draft began | switches to three columns: base, current, proposed
E4: Submit change | records the draft as a change on its issue | disabled until the check passes; the designer cannot approve
E5: Revisions | numbered revisions and the changed counts | selecting one compares it
I1: entry: Compare with current in the Features view, or ⌘3
I2: Comments go to the issue (DLG-CMN-04)
A1: Changed elements are announced "Added: affected crew"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Revision compare", id: "SCR-DES-02", device: .desktop, chrome: "none")

SIOWindow(app: "MockItOut", context: "CallSheet ▸ Design", views: ["Features", "Canvas", "Compare", "Components"], view: "Compare", role: "UX Designer", selection: "Inbox", inbox: 2) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("SCR-CALL-02 Department list").font(.title3)
      Pill(text: "revision 2", tint: "#7048e8")
      Spacer()
      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).id("E1")
    }
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Current 0.3.1").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30"); Row("Grip · 07:00") }
      }
      VStack(alignment: .leading, spacing: 4) {
        Text("Proposed").font(.caption).foregroundStyle(.secondary)
        List { Row("Camera · 06:30").selected(); Row("Grip · 07:00"); Row("Affected crew: 6", subtitle: "new element").background("#d3f9d8") }
      }
    }
    .id("E2")
    Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3")
    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4") }
    Spacer()
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Changes").font(.headline)
    Text("1 added · 0 removed · 0 moved").font(.caption)
    Text("Revisions").font(.headline)
    Row("Revision 2", subtitle: "from the agent"); Row("Revision 1", subtitle: "you")
  }
  .padding(10).frame(width: 260).id("E5")
} terminal: {
  AgentDock(tabs: ["ux-designer · #57"], lines: ["⏺ posted revision 2 to #57"])
}
<!-- file: prose.md -->
Current and proposed designs compared side by side, overlaid or as text; a moved base shows a three-way compare.
