---
id: DLG-DEF-03
title: Hold or withdraw work item
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
kind: Sheet
serves: [F-DEF-4]
satisfies: [F-DEF-4.AC1, F-DEF-4.AC2, F-DEF-4.AC3]
uses: [PAT-1, PAT-5]
over: SCR-DEF-02
source: [SRC-2#DLG-DEF-03]
hash: 04c939f72024
pins: [definition@0.2.0]
---

E1: Mode | Put on hold or Withdraw | hold needs a reason and may take a date for a reminder; withdraw needs a reason
E2: Reason | free text | required in both modes; recorded as a comment with the acting role
E3: Consequences | the item's open downstream issues, queue entries and merged changes | read-only list; each issue shows the state it will leave; merged changes are marked in red with their commit
E4: Primary action | Put on hold or Withdraw… | Withdraw… opens a confirmation (DLG-CMN-03) that counts the issues and changes; hold acts at once
S1: state locked-issue: a downstream issue is held by a running queue entry → the list says so and offers to cancel the entry as part of the action
S2: state failed: a command failed part way → the sheet lists what was done and what was not, with Retry for the rest (PAT-5)
I1: entry: Put on hold… or Withdraw… in a card's context menu (SCR-DEF-01) or the Item menu of the feature detail (SCR-DEF-02)
I2: Resume is a menu item on a held card; it acts at once and restores the previous labels
A1: The consequences are read before the primary action; the destructive action is not the default button
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Hold or withdraw work item", id: "DLG-DEF-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Withdraw work item").font(.title3); Spacer(); IDChip(id: "F-13") }
  SegmentedControl(items: ["Put on hold", "Withdraw"], selected: "Withdraw").id("E1")
  TextEditor(text: "Weather is now out of scope for the first release.").frame(height: 60).id("E2")
  Text("Withdrawing will").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Text("Close as not planned: design issue #31, specification issue #12").font(.caption)
    Text("Cancel the queue entry for #44 (planned)").font(.caption)
    Text("Report merged code to the developer: CallSheet-macOS 3e9a1c2").font(.caption).foregroundStyle("#e03131")
  }.padding(8).border(.separator).cornerRadius(6).id("E3").ref("F-DEF-4.AC3")
  HStack { Spacer(); Button("Cancel"); Button("Withdraw…").buttonStyle(.borderedProminent).id("E4") }
}
.padding(16).frame(width: 520)
<!-- file: prose.md -->
A sheet over the feature board or the feature detail.
