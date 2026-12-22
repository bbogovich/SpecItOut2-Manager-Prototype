---
id: SCR-DOC-03
title: Draft review
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DOC
kind: View
serves: [F-DOC-3]
satisfies: [F-DOC-3.AC4, F-DOC-3.AC5]
uses: [PAT-3, PAT-6, ST-8]
source: [SRC-10#review-batches, SRC-9#spec-editor]
hash: c0aa27349c8a
pins: [definition@0.2.0]
---

E1: Draft summary | the agent's `status.json` summary and the annotations it answers | read-only; round number; the dot of the session that drafts
E2: Comparison | the current page and the agent's draft, line by line | red for removed, green for added; each changed block can be collapsed; a banner appears if the page changed since the draft began
E3: Actions | the draft | Accept files it as an issue (UC-DOC-04); Revise… asks for more with another round; Discard deletes the draft
E4: Note | what Accept does | "Accept files a change request with this diff. No page is edited."
S1: state drafting: the agent has not finished → "Agent is drafting", dot and Stop; the comparison is empty
S2: state drafted: status is drafted → comparison and actions enabled
S3: state failed: status is failed → the agent's message with Retry and Show transcript
S4: state page changed: the page changed since the draft began → three-way comparison; Accept asks to confirm
S5: state waiting: the agent asked a question → "Waiting for you in the terminal" and the dock opens (UC-SESS-03)
I1: entry: after Ask agent to draft… (UC-DOC-04); a draft in the Inbox
I2: ⌘↩ accepts the draft; Esc closes the view and keeps the draft
A1: Changes are announced as "added paragraph" and "removed paragraph"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Draft review — SpecItOut", id: "SCR-DOC-03", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Specify", role: "Spec Maintainer", selection: "Docs") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Draft for 2 annotations · round 1").font(.title3); Pill(text: "drafted", tint: "#1c7ed6"); Spacer(); Text("call-times.md").font(.callout).monospaced() }
    Text("Summary: adds a 30-minute grace window; changes one paragraph and adds one.").font(.callout).foregroundStyle(.secondary).id("E1")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 4) {
        Text("Current page").font(.caption).foregroundStyle(.secondary)
        Text("  Changing a call time notifies every member of the department within one minute.").font(.callout).monospaced().padding(4).background("#ffe3e3")
        Text("  The grid shows one row per department.").font(.callout).monospaced()
      }
      .frame(maxWidth: .infinity)
      VStack(alignment: .leading, spacing: 4) {
        Text("Draft").font(.caption).foregroundStyle(.secondary)
        Text("+ Changing a call time notifies every member of the department within one minute, unless the change is within 30 minutes of the call.").font(.callout).monospaced().padding(4).background("#d3f9d8")
        Text("+ A late call keeps its grace window for 30 minutes.").font(.callout).monospaced().padding(4).background("#d3f9d8")
        Text("  The grid shows one row per department.").font(.callout).monospaced()
      }
      .frame(maxWidth: .infinity)
    }
    .padding(8).border(.separator).id("E2")
    HStack { Button("Discard").foregroundStyle("#e03131"); Button("Revise…"); Spacer(); Button("Accept — file as issue").buttonStyle(.borderedProminent) }.id("E3")
    Text("Accept files a change request with this diff. No page is edited.").font(.caption).foregroundStyle(.secondary).id("E4")
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock(tabs: ["Spec author · F-14"], lines: ["⏺ Wrote draft/call-times.md", "⏺ status.json: drafted"])
}
<!-- file: prose.md -->
The reading of an agent's draft before it enters the project. The draft is never applied to the page; accepting it files the change for the project's own process.
