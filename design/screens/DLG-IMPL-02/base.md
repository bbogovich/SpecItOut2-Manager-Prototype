---
id: DLG-IMPL-02
title: Answer clarification
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
kind: Sheet
serves: [F-IMPL-2]
satisfies: [F-IMPL-2.AC2, F-IMPL-2.AC3]
uses: [PAT-1, PAT-4, APP-2]
source: [SRC-2#DLG-IMPL-02]
over: SCR-IMPL-01
hash: 8c7fab1046fd
pins: [definition@0.2.0]
---

E1: Question | the agent's question comment and the agent that asked | read-only; requirements it cites are chips
E2: Issue context | the issue's body and spec references | collapsible
E3: Answer | a text field | plain text; Send answer is enabled when it is not empty
E4: Send answer | the primary button | adds the comment under the person's actor and sets feedback-provided
S1: state changed: the issue is no longer at needs-clarification → the sheet shows what changed and the answer already given
I1: entry: Answer… on an amber row (SCR-IMPL-01) or on a waiting session (SCR-SESS-02); ⌘↩ sends; Esc cancels and keeps the draft
A1: The sheet is read as 'Answer the question on issue 57 from the implementer'
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Answer clarification — BuildItOut", id: "DLG-IMPL-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer the question on").font(.headline); IDChip(id: "#57") }
  VStack(alignment: .leading, spacing: 4) {
    Text("implementer asked").font(.caption).foregroundStyle(.secondary)
    Text("R-CAL-007 says a department needs a call time, but the sample show has Catering without one. Should the grid show a blank cell, or block saving the show?").font(.callout)
    HStack { IDChip(id: "R-CAL-007"); IDChip(id: "R-CAL-004") }
  }.padding(8).border(.separator).cornerRadius(6).id("E1")
  DisclosureGroup("Issue context") {
    Text("Departments without a call time. Spec references: R-CAL-007 at spec 1.2.0.").font(.caption)
  }.id("E2")
  VStack(alignment: .leading, spacing: 4) {
    Text("Your answer").font(.subheadline)
    TextField("Answer", text: "Show a blank cell and a warning icon. Saving is allowed; the call sheet export lists the department as 'to be set'.").frame(height: 70).id("E3")
  }
  HStack {
    Text("Recorded as a comment by ana, Developer").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel")
    Button("Send answer").buttonStyle(.borderedProminent).id("E4")
  }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
The question and the answer side by side with the context the agent used.
