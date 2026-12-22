---
id: DLG-SHELL-04
title: Re-entry note
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SHELL
kind: Sheet
serves: [F-NAV-3]
satisfies: [F-NAV-3.AC1, F-NAV-3.AC2, F-NAV-3.AC3, F-NAV-3.AC4]
uses: [PAT-7]
source: [SRC-2#DLG-SHELL-04, SRC-2#UXD-25]
hash: b9b7e8f465d8
pins: [definition@0.2.0]
---

E1: Last note | the note left at the end of the previous sitting: where things stood, what was next, open questions, with its date and author | read-only when opening; editable when ending
E2: Where things stand | text | free text of a few lines; kept with the project's knowledge
E3: What is next | text | free text; each line may hold an ID chip
E4: Open questions | text | free text; a line starting with a chip becomes a link
E5: Agents still running | the sessions that will go on after the sitting | read-only list; shown only when sessions exist
E6: Draft with agent | a short agent session that reads the day's activity and writes a proposal into the three fields | the proposal is shown for editing and is kept only after Save (UXD-7)
E7: Save | the primary action when ending a sitting; Continue when starting | records the note; closes the sheet
S1: state starting: a previous note exists → E1 shown and Continue offered
S2: state ending: End Sitting (⇧⌘E) → E2…E4 editable, E6 and E7 offered
S3: state drafting: the agent is working → fields locked, "Drafting…" with Stop
S4: state draft failed: the session failed → the person's text is kept and a line names the failed command (DLG-CMN-04)
I1: entry: opening a workspace shows it once per sitting; Session ▸ End Sitting (⇧⌘E) or closing the last window of the workspace
I2: ⌘↩ saves or continues; Esc dismisses without saving and asks nothing
A1: The note's fields are labelled; the draft's arrival is announced
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Re-entry note", id: "DLG-SHELL-04", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("End sitting · CallSheet").font(.title3)
  Text("Last note, ben, Tuesday: F-12 waits on the rounding decision; #41 passing; ask ana about time zones.").font(.caption).foregroundStyle(.secondary).id("E1")
  Form {
    TextEditor(text: "F-12 approved. #41 implemented, review report generated.").frame(height: 50).id("E2")
    TextEditor(text: "Approve #41 review. Answer #57 (time zone). Start F-14 design.").frame(height: 50).id("E3")
    TextEditor(text: "Does F-14 need paper output? Ask the production office.").frame(height: 50).id("E4")
  }
  Text("Still running after you leave: Implementer · #43").font(.caption).id("E5")
  HStack { Button("Draft with agent", systemImage: "sparkles").id("E6"); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).id("E7") }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
The note is what the next sitting, a colleague or an agent reads first. It is short on purpose.
