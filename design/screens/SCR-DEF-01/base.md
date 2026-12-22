---
id: SCR-DEF-01
title: Feature board
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
kind: View
serves: [F-DEF-3]
satisfies: [F-DEF-3.AC1, F-DEF-3.AC2, F-DEF-3.AC3, F-DEF-3.AC4]
uses: [APP-1, APP-6, ST-1, PAT-4]
source: [SRC-2#SCR-DEF-01, SRC-2#UXD-19]
hash: b4f2926d105d
pins: [definition@0.2.0]
---

E1: Toolbar | New feature…, search by ID or title, filters for priority, release and overlay | New feature… opens the New feature sheet (DLG-DEF-01); filters narrow the cards without changing any state
E2: Board columns | the definition project's work items, derived from labels, queue entries and commits (ST-1) | six columns, New, Defined, Designing, Specifying, Implementing and testing, Accepted and delivered, each with a count; a column holds a card only when the item has reached that stage
E3: Status notice | fixed text | explains that cards move when the work moves; shown under the board and again when a drag is refused
E4: Why-here inspector | the selected card's stage cause: the label, queue entry or commit, what blocks it, and what moves it next | read-only; the primary action is Open feature
E5: Feature card | ID chip, title and overlay pills: blocked, suspect, on hold, architect review, bug count | a card has exactly one column; the context menu has Open, Change request…, Put on hold…, Withdraw… and Copy link
S1: state empty: no work item exists → "No features yet" with New feature…
S2: state loading: the first query is running → column skeletons, no counts
S3: state stale: a refresh failed → banner naming the failed command with Retry and Show log (PAT-5); cards stay as last read and are dimmed
S4: state read-only: the person is not the Product Owner of the project → New feature… and the card menu's actions are disabled with the reason on hover
I1: entry: Define in the view picker (⌘1), the home view of SpecItOut for the Product Owner (APP-8)
I2: Return on a card opens Feature detail (SCR-DEF-02); ⌘N opens New feature (DLG-DEF-01)
I3: dragging a card to another column is refused: the card returns and E3's text appears; there is no other way to set a stage (UXR-DEF-001)
I4: a card's Change request… opens DLG-DEF-02; Put on hold… and Withdraw… open DLG-DEF-03
I5: a card changes within five seconds of its issue changing in any app of the suite (PAT-9)
A1: A card is read as "Feature F-10, Share a sheet by link, Implementing and testing, blocked"; columns are lists with their counts; overlays are text, not colour alone
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Feature board — SpecItOut", id: "SCR-DEF-01", device: .desktop, chrome: "none")

struct BoardCard: View {
  var id: String
  var title: String
  var pills: [String] = []
  var tint: String = "#868e96"
  var body: some View {
    VStack(alignment: .leading, spacing: 4) {
      HStack(spacing: 4) { IDChip(id: id) }
      Text(title).font(.caption)
      HStack(spacing: 3) { ForEach(pills) { p in Pill(text: p, tint: tint) } }
    }
    .padding(6).border(.separator).cornerRadius(6).frame(maxWidth: .infinity, alignment: .leading)
  }
}

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.4.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Features").font(.title2)
      Spacer()
      SearchField("Filter by ID or title")
      Picker("Priority", selection: "All") { Text("All"); Text("High") }.pickerStyle(.menu)
      Button("New feature…", systemImage: "plus").buttonStyle(.borderedProminent)
    }.id("E1")
    HStack(alignment: .top, spacing: 6) {
      VStack(alignment: .leading, spacing: 6) {
        Text("New · 2").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-14", title: "Export a call sheet as PDF", pills: ["drafting"], tint: "#868e96")
        BoardCard(id: "F-12.CR-2", title: "Call times per department", pills: ["ready"], tint: "#f08c00")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Defined · 1").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-13", title: "Weather on the sheet", pills: ["on hold"], tint: "#868e96")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Designing · 1").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-11", title: "Crew contact list", pills: ["suspect"], tint: "#e8590c")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Specifying · 1").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-12", title: "Call times per department", pills: ["architect review"], tint: "#7048e8")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Implementing · 2").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-9", title: "Shoot day calendar", pills: ["2 bugs"], tint: "#e03131")
        BoardCard(id: "F-10", title: "Share a sheet by link", pills: ["blocked"], tint: "#e03131")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Accepted · 3").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-7", title: "Location notes", pills: ["v1.2.0"], tint: "#868e96")
        BoardCard(id: "F-8", title: "Cast and crew roster", pills: ["accepted"], tint: "#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
    }
    .id("E2").ref("F-DEF-3.AC1")
    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).id("E3").ref("F-DEF-3.AC2")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-10 is here").font(.headline)
    HStack { IDChip(id: "F-10"); Pill(text: "blocked", tint: "#e03131") }
    Text("Implementing: issue #38 in-progress").font(.caption)
    Text("Blocked by #41 (in-review)").font(.caption).foregroundStyle(.secondary)
    Text("Next: review approved, then verified").font(.caption).foregroundStyle(.secondary)
    Button("Open feature").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 240).id("E4")
} terminal: {
  AgentDock(tabs: ["Definition author · F-14", "Terminal"], lines: ["⏺ sdd-define F-14  drafting criteria", "⏺ sio change record 47 --kind additive --summary \"PDF export\"", "  waiting for definition-reviewer"])
}
<!-- file: prose.md -->
The board is the product owner's home. Each card sits where its issue's labels, queue entries and commits put it.
