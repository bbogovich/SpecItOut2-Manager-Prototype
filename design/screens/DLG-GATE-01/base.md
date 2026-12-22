---
id: DLG-GATE-01
title: Gate decision
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GATE
kind: Sheet
serves: [F-GEN-1, F-NAV-1]
satisfies: [F-GEN-1.AC1, F-GEN-1.AC2, F-GEN-1.AC5, F-NAV-1.AC2, F-NAV-1.AC5]
uses: [PAT-1, PAT-9]
used_by: every gate of every app
source: [SRC-2#DLG-GATE-01, SRC-2#UXR-GEN-005]
hash: 0a0edf98a647
pins: [definition@0.2.0]
---

E1: Gate header | the gate's name (Define, Design, Specification change set, Review, Acceptance, Release, Waive…), the item's ID chip and title, and its author (agent or person) | read-only
E2: Evidence | the item's text or its diff against the approved base, the report, the checks that ran and their results | read-only; ⌘D opens the diff in full; Tab walks the evidence; the hash shown is the one the decision will be bound to
E3: Consequences | what the decision changes: what becomes approved, the suspects raised, the queue entries or issues that change, the version that will move | read-only list in plain words, one line each
E4: Acting role | the role the decision is recorded in | a pop-up of the roles held that own this gate; fixed when only one
E5: Chain | the gates that follow for the same person, as numbered steps with the current one marked (UC-NAV-08) | read-only; Stop here closes the sheet and leaves the remaining gates in the Inbox; absent when no gate follows
E6: Comment and reason | text | required for Request changes (the feedback) and Reject (the reason); optional for Approve; may include chips
E7: Decision controls | Approve, Request changes, Reject, Cancel | Approve is the primary action (⌘↩) and is unavailable until evidence is present, with the missing evidence named; Request changes ⌥⌘↩; Reject ⌘⌫; Esc cancels
S1: state evidence missing: no report or checks yet → Approve is not offered; the sheet states what is missing and the command or agent that produces it
S2: state changed meanwhile: the item's hash differs from the one shown → the evidence reloads, a strip "Changed meanwhile" names what changed and the person decides again (PAT-9)
S3: state read-only: the person holds no role for this gate → the evidence is shown and the sheet names the role that decides; no decision controls
S4: state recording: the decision is being written → controls locked with a progress line
S5: state failed: recording failed (command, signature or conflict) → no decision is made; a banner names the failed command with Retry and Show log (DLG-CMN-04)
S6: state done: the decision is recorded → a line with what happened; if a step follows, the sheet moves to it, otherwise it closes
I1: entry: Decide… on an Inbox row or an item (⌘↩, UC-NAV-02, UC-GATE-01); the owning view of any gate; a notification
I2: Approve ⌘↩, Request changes ⌥⌘↩, Reject ⌘⌫, Cancel Esc; the keyboard alone completes the gate (UXR-GEN-018)
I3: chained steps: only gates already waiting on the same person, with their evidence present, are chained — never a gate whose work has not happened yet; after each decision the next step opens with its own evidence and its own record (FL-GATE-01)
I4: no decision can be undone; a reversal is a new decision, which the sheet names in its consequences when the item was decided before
A1: The sheet is announced as "Gate decision, Define, feature F-12, step 1 of 2"; the evidence is read before the controls; disabled Approve is read with its reason
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Gate decision", id: "DLG-GATE-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Define gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("Step 1 of 2").font(.caption).foregroundStyle(.secondary) }.id("E1")
  Text("Written by agent definition-author · reviewed by definition-reviewer").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Diff against 0.4.0: 1 feature added, 3 acceptance criteria").font(.caption)
    Text("Review report: 4 checks passed, 0 findings").font(.caption)
    Text("Bound to hash 3e07e97d44d5").font(.caption).foregroundStyle(.secondary)
    Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus")
  }.padding(8).border(.separator).cornerRadius(6).id("E2")
  VStack(alignment: .leading, spacing: 3) {
    Text("Approving will").font(.subheadline)
    Text("· make F-12 defined and raise 2 suspects on designs").font(.caption)
    Text("· queue the design of F-12 for the designer").font(.caption)
    Text("· move the definition from 0.4.0 to 0.5.0 when released").font(.caption)
  }.id("E3")
  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner"); Text("Reviewer") }.id("E4") }
  HStack(spacing: 6) { Text("Then:").font(.caption); Pill(text: "1 Define", tint: "#7048e8"); Pill(text: "2 Change request F-9.CR-1", tint: "#868e96"); Button("Stop here") }.id("E5")
  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 48).id("E6")
  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent) }.id("E7").ref("F-GEN-1.AC1")
}
.padding(16).frame(width: 600)
<!-- file: prose.md -->
The same sheet decides every gate in the lifecycle. A person sees the evidence, reads what the decision will change, and decides in a named role; the sheet never decides anything on its own.
