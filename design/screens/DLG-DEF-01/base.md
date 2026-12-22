---
id: DLG-DEF-01
title: New feature
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
kind: Sheet
serves: [F-DEF-1]
satisfies: [F-DEF-1.AC1, F-DEF-1.AC4]
uses: [PAT-5]
over: SCR-DEF-01
source: [SRC-2#DLG-DEF-01]
hash: 8f90a0488c4a
pins: [definition@0.2.0]
---

E1: Title | suggested from the first sentence of the brief | editable; required
E2: Brief | free text, a few sentences | kept verbatim as the origin of the feature; required; markdown allowed
E3: Priority | high, medium, low | defaults to medium
E4: Personas | the personas of the product | optional; the agent proposes new ones when none fit
E5: File feature | creates the definition issue | primary; disabled while Title or Brief is empty; filing creates a feature issue at triage, closes the sheet and starts the definition-author agent
S1: state failed: the filing command failed → the sheet stays open, the error and the failed command are shown with Retry; nothing is filed and the text is kept (PAT-5)
S2: state duplicate: the title matches an existing feature → a notice names it and offers Change request… instead
I1: entry: New feature… on the board (⌘N), SCR-DEF-01
I2: Cancel or Esc closes the sheet; a draft with text asks to keep it as an unfiled draft
I3: ⌘↩ files the feature when the primary action is enabled
A1: Fields are labelled; the primary action is read with the reason when disabled
<!-- file: mockup.mockitdown -->
import SwiftUI
@Screen(title: "New feature", id: "DLG-DEF-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("New feature").font(.title3)
  Text("CallSheet ▸ Definition 0.4.0").font(.caption).foregroundStyle(.secondary)
  Form {
    TextField("Title", text: "Export a call sheet as PDF").id("E1")
    TextEditor(text: "People who cannot open the app need the sheet as a file. They should get one page per day, readable on a phone.").frame(height: 110).id("E2").ref("F-DEF-1.AC1")
    Picker("Priority", selection: "Medium") { Text("High"); Text("Medium"); Text("Low") }.id("E3")
    Picker("Personas", selection: "Production coordinator") { Text("Production coordinator"); Text("Crew member") }.id("E4")
  }
  Text("An agent drafts criteria, use cases and personas from the brief. Nothing is approved until you decide it.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("File feature").buttonStyle(.borderedProminent).id("E5") }
}
.padding(16).frame(width: 520)
<!-- file: prose.md -->
A sheet over the feature board or the feature detail.
