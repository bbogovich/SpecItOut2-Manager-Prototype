---
id: DLG-DOC-01
title: Annotation composer
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
kind: Sheet
serves: [F-DOC-2, F-DOC-3]
satisfies: [F-DOC-2.AC2, F-DOC-3.AC1, F-DOC-3.AC2]
uses: [PAT-6, ST-8]
over: SCR-DOC-01
source: [SRC-2#PAT-6, SRC-10#annotations]
hash: 98e735f6c39e
pins: [definition@0.2.0]
---

E1: Anchor quote | the marked text with its page, source file and line, and the site version | read-only; shows "block" or "selection"; the quote is kept with the annotation whatever happens to the page
E2: Kind | comment, clarification, change request, page note, prompt for an agent | comment stays local; the others file when the person clicks File…
E3: Target project | the projects the tier's issues go to | defaults to the tier's project; a prompt kind shows the agent skill instead
E4: Body | the person's text | required for every kind; keeps a draft if the sheet is cancelled
E5: File… | kind, target, body and anchor | runs the project's issue or notes client with `--anchor-json`; the chip of the result replaces the button
S1: state saving: the client is running → buttons disabled with a spinner
S2: state failed: the client reported an error → its words with Retry and Show log; the annotation stays a draft (DLG-CMN-04)
I1: entry: after marking a passage (UC-DOC-02); Edit on an annotation row
I2: ⌘↩ files; Esc keeps the draft and closes
A1: The quote is read before the fields
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Annotation composer", id: "DLG-DOC-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Annotate passage").font(.title3).bold()
  VStack(alignment: .leading, spacing: 2) {
    Text("Specification 1.2.0 · call-times.md line 14").font(.caption).foregroundStyle(.secondary)
    Text("“Changing a call time notifies every member of the department within one minute.”").font(.callout).padding(8).background("#fff4e0").cornerRadius(6)
  }.id("E1")
  HStack { Text("Kind").frame(width: 90); Picker("Kind", selection: "Change request") { Text("Comment"); Text("Clarification"); Text("Change request"); Text("Page note"); Text("Prompt for an agent") } }.id("E2")
  HStack { Text("Project").frame(width: 90); Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet Definition") } }.id("E3")
  VStack(alignment: .leading, spacing: 2) { Text("Comment"); TextEditor(text: "Late calls need a 30-minute grace window before members are notified.").frame(height: 80) }.id("E4")
  HStack { Button("Delete").foregroundStyle("#e03131"); Spacer(); Button("Cancel"); Button("Save draft"); Button("File…").buttonStyle(.borderedProminent).id("E5") }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
One sheet for every kind of annotation, with the quote on top so the person always sees what they are talking about.
