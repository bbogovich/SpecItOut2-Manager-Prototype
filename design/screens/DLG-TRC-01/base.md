---
id: DLG-TRC-01
title: Confirm suspect
status: active
version: 0.1.0
rev: 0
maturity: draft
area: TRC
kind: Sheet
serves: [F-TRC-2]
satisfies: [F-TRC-2.AC3, F-TRC-2.AC4]
uses: [PAT-1]
over: SCR-TRC-02
source: [SRC-2#DLG-TRC-01]
hash: c4c70903297e
pins: [definition@0.2.0]
---

E1: Suspect | the item, the upstream item that changed and the clause | read-only chips with versions
E2: Reason | the person's sentence | required; becomes the comment on the item's issue
E3: Effect | the repin that will run and where the reason is posted | read-only text naming the acting role and alias
E4: Confirm | reason and effect | runs the repin and posts the reason; disabled until the reason is not empty
S1: state failed: the plugin command failed → the sheet stays with the error (DLG-CMN-04)
I1: entry: Confirm… on a suspect (SCR-TRC-02), or in the owning app's item view
I2: ⌘↩ confirms; Esc cancels
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Confirm suspect", id: "DLG-TRC-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Confirm that UC-DEF-05 still holds").font(.title3).bold()
  HStack { IDChip(id: "UC-DEF-05"); Text("cites"); IDChip(id: "F-12.AC2"); Text("changed in definition 0.4.0").font(.caption).foregroundStyle(.secondary) }.id("E1")
  VStack(alignment: .leading, spacing: 2) { Text("Why nothing needs to change"); TextEditor(text: "The use case does not state the notification time; the AC change is within its wording.").frame(height: 70) }.id("E2")
  Text("This repins UC-DEF-05 to definition 0.4.0 and posts the reason on issue #44, as Product Owner (ana).").font(.caption).foregroundStyle(.secondary).id("E3")
  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).id("E4") }
}
.padding(16).frame(width: 520)
<!-- file: prose.md -->
One sentence of reason is the price of saying nothing needs to change.
