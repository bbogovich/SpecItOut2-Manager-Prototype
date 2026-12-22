---
id: DLG-VIBE-03
title: Prompt about this
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: Sheet
serves: [F-VIBE-5]
satisfies: [F-VIBE-5.AC4, F-VIBE-5.AC5]
uses: [APP-3, PAT-6]
over: SCR-VIBE-03
source: [SRC-4#16, SRC-10#annotations]
hash: 86a83231a45b
pins: [definition@0.2.0]
---

E1: Citation | the selected item and clause, or file and line range, with its text | read-only; Add another citation adds more
E2: Prompt text | free text | required
E3: Send to the chat session | types the citations and the text into the prototype's chat session | switches to the Prompt view
S1: state session busy: the chat session is handling another prompt → the prompt waits and is sent when it is idle
I1: entry: Prompt about this on a block or code line (⌥⌘A)
I2: ⌘↩ sends; Esc closes
A1: The citation is read as "About R-SHOT-004 clause C2"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Prompt about this", id: "DLG-VIBE-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Prompt about this").font(.title3)
  VStack(alignment: .leading, spacing: 4) {
    HStack { IDChip(id: "R-SHOT-004"); Text("C2").font(.caption) }
    Text("A drag handle on each row reorders shots inside a scene.").font(.callout)
  }
  .padding(8).border(.separator).cornerRadius(6).id("E1")
  Text("or, for code: Sources/ShotList/ShotStore.swift:84-97").font(.caption).foregroundStyle(.secondary)
  TextField("What do you want?", text: "Show the scene number on the handle too.").frame(height: 70).id("E2")
  HStack { Button("Add another citation"); Spacer(); Button("Cancel"); Button("Send to the chat session").buttonStyle(.borderedProminent).id("E3") }
}
.padding(16).frame(width: 480)
<!-- file: prose.md -->
The sheet that turns a cited item or code line into a prompt for the chat session.
