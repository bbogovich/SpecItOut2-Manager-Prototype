---
id: DLG-VIBE-01
title: Answer a parked question
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: Sheet
serves: [F-VIBE-4]
satisfies: [F-VIBE-4.AC1, F-VIBE-4.AC2, F-VIBE-4.AC3]
uses: [APP-3, PAT-1]
over: SCR-VIBE-01
source: [SRC-4#vibe-answer]
hash: 51a9ae2601cd
pins: [definition@0.2.0]
---

E1: Question | the agent's comment on the issue | read-only; links to the cited documents
E2: Options | the options the agent offered | one choice; none is preselected when the agent had no preference
E3: Detail | free text | added to the answer
E4: Answer and re-queue | records the comment, sets feedback-provided then ready and queues the issue again | disabled until an option or text is given
S1: state answered meanwhile: someone answered → "Answered 2 min ago by ben"; Close only (PAT-9)
I1: entry: the Inbox row "Answer #44", a failed entry in the Run view, or a notification
I2: ⌘↩ answers; Esc closes
A1: The question is read first, then the options
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Answer a parked question", id: "DLG-VIBE-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer #44").font(.title3); IDChip(id: "#44"); Pill(text: "needs-clarification", tint: "#f08c00") }
  Text("Filter by crew member").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Text("Question from the implementer, 14:51").font(.caption).foregroundStyle(.secondary)
    Text("R-SHOT-009 says \"filter by crew\" but the model has no crew field. Should I add a crew list to each shot, or filter on the department name?")
  }
  .padding(8).border(.separator).cornerRadius(6).id("E1")
  RadioGroup("Options offered") { RadioButton("Add a crew list to each shot", selected: true); RadioButton("Filter on the department name") }.id("E2")
  TextField("Add detail", text: "Crew is a list of handles, shown as chips.").id("E3")
  Text("Waiting behind it: #45 Crew call list").font(.caption).foregroundStyle(.secondary)
  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4") }
}
.padding(16).frame(width: 520)
<!-- file: prose.md -->
The sheet where a parked question is answered and its issue queued again.
