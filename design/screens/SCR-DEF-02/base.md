---
id: SCR-DEF-02
title: Feature detail
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
kind: View
serves: [F-DEF-2, F-DEF-1, F-DEF-3]
satisfies: [F-DEF-2.AC1, F-DEF-2.AC5, F-DEF-2.AC6, F-DEF-2.AC7, F-DEF-1.AC3]
uses: [APP-1, PAT-1, PAT-3, PAT-4, PAT-9]
source: [SRC-2#SCR-DEF-02, SRC-2#UXD-19]
hash: 0008ccd168cc
pins: [definition@0.2.0]
---

E1: Approve… | the Define gate for this item | primary and prominent; disabled with a reason on hover while a marker is unanswered, the check fails or the item is not at ready; opens the gate sheet (DLG-GATE-01)
E2: Version switch | Current, Agent draft, Changes | Current shows the approved wording; Agent draft the proposed wording; Changes the two together with changed clauses marked
E3: Clause list | goal, capabilities, acceptance criteria, use cases and personas of the item | each clause has an ID chip, a Comment… action and its marks: new, changed, supersedes
E4: Clarification markers | the agent's open questions with their options and the clause concerned | an answer is typed or chosen and saved as a comment; the last answer returns the item to the agent
E5: Comments | the issue's comments with author and role, and the reviewer's findings | read-only text; Comment… opens the composer (DLG-CMN-02); a stakeholder's comments never change state
E6: Inspector | the item's kind, base version, what it supersedes, and the items approval will make suspect | read-only; each chip opens its item; the suspect list is the one shown in the gate sheet
S1: state draft-in-progress: the agent is still drafting → the clause list is read-only with the agent's tab named; Approve… is disabled
S2: state waiting-on-you: markers exist → the markers pane is expanded and the header shows the count
S3: state changed-meanwhile: the draft changed since opening → a strip "Changed meanwhile" with Show changes (PAT-9)
S4: state read-only: the person is a contributing stakeholder → Approve… and Change request… are not shown; Comment… is
I1: entry: Return on a card of the board (SCR-DEF-01); an Inbox row (SCR-SHELL-06); a deep link `specitout://open?id=F-12`
I2: Change request… in the breadcrumb or Item menu opens DLG-DEF-02; Put on hold… and Withdraw… open DLG-DEF-03
I3: ⌘↩ opens the gate sheet on the item when Approve… is enabled (DLG-GATE-01)
I4: an ID chip opens the item in the Trace view (SCR-TRC-01) or here when it is a definition item
I5: Edit as change request… (V2) switches to the edit mode (SCR-DEF-03)
A1: The header is read as "Change request F-12.CR-2, ready, one question unanswered"; markers are announced as questions with their clause; the approve control states why it is disabled
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Feature detail — SpecItOut", id: "SCR-DEF-02", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.4.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Features ▸").font(.caption).foregroundStyle(.secondary)
      IDChip(id: "F-12.CR-2")
      Text("Call times per department").font(.title3)
      Pill(text: "New", tint: "#868e96")
      Pill(text: "ready", tint: "#f08c00")
      Pill(text: "1 question", tint: "#e03131")
      Spacer()
      Button("Change request…")
      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").ref("F-DEF-2.AC1")
    }
    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft").id("E2").ref("F-DEF-2.AC7")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("Acceptance criteria").font(.headline)
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC2"); Text("A call time is set per department, not per sheet.").font(.callout); Pill(text: "supersedes", tint: "#e8590c") }
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC5"); Text("A department without a call time shows the sheet's default.").font(.callout); Pill(text: "new", tint: "#2f9e44") }
        Text("Use cases").font(.headline)
        Text("UC-1  Set a call time for a department").font(.callout)
      }.frame(maxWidth: .infinity, alignment: .topLeading).id("E3")
      VStack(alignment: .leading, spacing: 6) {
        Text("Clarification markers").font(.headline)
        VStack(alignment: .leading, spacing: 4) {
          Text("[?] Does a department's time apply to its crew on night shoots too?").font(.callout)
          Text("Options: yes · no, nights keep the sheet's time").font(.caption).foregroundStyle(.secondary)
          TextField("Your answer", text: "")
          Button("Save answer")
        }.padding(8).border("#f08c00").cornerRadius(6)
      }.frame(width: 300).id("E4").ref("F-DEF-2.AC1")
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Comments · 2").font(.headline)
      Text("ben (stakeholder): Nights are the case that goes wrong today.").font(.caption)
      Text("definition-reviewer: AC5 overlaps F-12.AC3; confirm which wins.").font(.caption).foregroundStyle(.secondary)
    }.id("E5")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-12.CR-2").font(.headline)
    Text("Revision of F-12 at 0.4.0").font(.caption)
    Text("Supersedes F-12.AC2").font(.caption)
    Divider()
    Text("Approval will make suspect").font(.caption).foregroundStyle(.secondary)
    HStack { IDChip(id: "SCR-12"); IDChip(id: "R-CAL-004") }
  }
  .padding(10).frame(width: 240).id("E6")
} terminal: {
  AgentDock(tabs: ["Definition author · F-12.CR-2", "Terminal"], lines: ["⏺ [?] marker 1 waits for the product owner", "⏺ sio issues label 52 --set needs-clarification"])
}
<!-- file: prose.md -->
The detail of one feature or change request, where the owner reads, answers and decides.
