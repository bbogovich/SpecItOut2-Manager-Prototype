---
id: DLG-VIBE-02
title: Graduate wizard
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: Sheet
serves: [F-VIBE-6]
satisfies: [F-VIBE-6.AC2, F-VIBE-6.AC3, F-VIBE-6.AC4, F-VIBE-6.AC5, F-VIBE-6.AC6]
uses: [APP-3, PAT-1, PAT-5]
over: SCR-VIBE-04
source: [SRC-4#vibe-graduate]
hash: a4a2711fac06
pins: [definition@0.2.0]
---

E1: Check results | each readiness condition as passing or failing with the reason | a failing row links to the view that fixes it
E2: Known gaps | text per gap the person accepts | Add gap records it; gaps are kept in the decision
E3: Freeze notice | what freezing does | read-only; stops the run first
E4: Targets | layout, project names and implementation kind | federated, consolidated or standalone
E5: Graduate | the final confirmation | records the decision, freezes, creates the SpecItOut projects
S1: state step 2: decision → the person's reason is required before Freeze
S2: state failed after freeze: the new projects were not created → the prototype stays frozen; Retry targets only
I1: entry: Graduate… in the Health view or the prototype menu
I2: Back and Cancel are available until Graduate; after it, only Close
A1: Steps are announced "Step 1 of 5"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Graduate wizard", id: "DLG-VIBE-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Graduate ShotList-Prototype").font(.title3); Spacer(); Text("Step 1 of 5 · Check").font(.caption).foregroundStyle(.secondary) }
  VStack(alignment: .leading, spacing: 3) {
    Label("Worktrees clean", systemImage: "checkmark.circle.fill")
    Label("Documents check passes, no drafts or suspects", systemImage: "checkmark.circle.fill")
    Label("Acceptance criteria and test cases present", systemImage: "checkmark.circle.fill")
    Label("Design coverage: 2 screens have no mockup", systemImage: "exclamationmark.triangle.fill")
    Label("No open questions", systemImage: "checkmark.circle.fill")
    Label("Health is yellow, not red", systemImage: "checkmark.circle.fill")
  }
  .id("E1")
  VStack(alignment: .leading, spacing: 4) {
    Text("Known gaps").font(.headline)
    TextField("Gap", text: "Two screens have no mockup; the export screen is drawn in the next project.")
    Button("Add gap", systemImage: "plus")
  }
  .id("E2")
  Text("Freezing stops the run, tags main, docs and issues as proto-v0.9.0, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).id("E3")
  Form {
    TextField("Layout", text: "federated")
    TextField("Projects", text: "ShotList (definition), ShotList-Design, ShotList-Spec, ShotList-macOS")
  }
  .id("E4")
  Text("The prototype stays frozen and is never converted.").font(.caption)
  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5") }
}
.padding(16).frame(width: 560)
<!-- file: prose.md -->
The graduation wizard: check, known gaps, freeze, targets and the final confirmation.
