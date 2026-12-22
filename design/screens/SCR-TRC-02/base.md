---
id: SCR-TRC-02
title: Gaps and suspects
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
kind: View
serves: [F-TRC-2]
satisfies: [F-TRC-2.AC1, F-TRC-2.AC2, F-TRC-2.AC3]
uses: [PAT-1, PAT-9, APP-6]
source: [SRC-2#SCR-TRC-02]
hash: 859a8489bb11
pins: [definition@0.2.0]
---

E1: Mode | suspects and gaps with counts | the segmented control switches the list
E2: Suspect list | the plugin's suspects | each row shows the item, the upstream item that changed, versions pinned and now, and the owner; selecting shows the comparison in the inspector
E3: Gap list | requirements without tests, features without designs, issues without a governing requirement | each row shows the item, the lack, the owner and age; Accept gap records a reason
E4: Inspector | the selected row's upstream change | Confirm… opens DLG-TRC-01; Revise… opens the item in its owning app (APP-7)
S1: state none: no suspects or gaps → "Nothing is suspect" or "Every requirement has a test case" with the date checked
S2: state stale: the check failed → banner with the failed command, Retry and Show log (DLG-CMN-04)
I1: entry: Trace, Suspects or Gaps; a suspect row of the Inbox
I2: ⌘↩ opens Confirm… on the selected suspect (DLG-TRC-01)
A1: Rows are read as "Suspect, use case DEF 05, cites feature 12, changed in 0.4.0, owner Product Owner"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Gaps and suspects — SpecItOut", id: "SCR-TRC-02", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Trace", role: "Product Owner", selection: "Trace") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Gaps and suspects").font(.title2); Spacer(); Picker("Show", selection: "Suspects") { Text("Suspects (2)"); Text("Gaps (5)") }.pickerStyle(.segmented) }.id("E1")
    List {
      Row("UC-DEF-05 · Add a call time", subtitle: "cites F-12 pinned 0.3.0, now 0.4.0", detail: "Product Owner").selected()
      Row("SCR-DEF-03 · Call-time grid", subtitle: "cites UC-DEF-05 pinned 0.3.0, now 0.4.0", detail: "UX Designer")
    }
    .id("E2")
    Text("Gaps").font(.headline)
    List {
      Row("R-CAL-009 · no test case", subtitle: "CallSheet-Spec · 4 days", detail: "Spec Maintainer")
      Row("F-15 · no design item", subtitle: "CallSheet Definition", detail: "Product Owner")
    }
    .id("E3")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Upstream change").font(.headline); IDChip(id: "F-12"); Text("AC2 changed: 1 minute → 30 seconds").font(.callout); Text("UC-DEF-05 cites F-12.AC2").font(.caption).foregroundStyle(.secondary); HStack { Button("Confirm…").buttonStyle(.borderedProminent); Button("Revise…") } }
  .padding(10).frame(width: 300).id("E4")
} terminal: {
  AgentDock()
}
<!-- file: prose.md -->
Suspects and gaps in one place, with owners. Confirming is a person's decision.
