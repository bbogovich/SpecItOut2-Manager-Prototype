---
id: SCR-VIBE-01
title: "Prototype window: Run view"
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
kind: Window
serves: [F-VIBE-3]
satisfies: [F-VIBE-3.AC1, F-VIBE-3.AC2, F-VIBE-3.AC3, F-VIBE-3.AC4, F-VIBE-3.AC5, F-VIBE-3.AC6]
uses: [APP-3, APP-6, ST-5, ST-7, PAT-2]
source: [SRC-4#16]
hash: 73f5cbd9707a
pins: [definition@0.2.0]
---

E1: Queue | entries with issue, title, milestone and state (planned, waiting, in-progress, done, failed) | in plan order; failed rows show their reason; selecting a row shows it in the inspector
E2: Run controls | run state stopped, playing, pausing or interrupted, with run id and start time | Play (⌥⌘P), Pause, Stop; Play is disabled when frozen or when nothing is planned
E3: Health chip | code status from the health check: green, yellow or red | click opens the Health view (⌘4); red holds features back
E4: Held back | planned feature entries held by health, with the reason | refactor entries still run; Continue anyway restarts Play with red allowed
E5: Runner inspector | the selected entry's issue, its runner session and the floors | Open the runner opens its tab in the dock
S1: state stopped: no run → "Stopped"; Play offered; the queue shows planned entries
S2: state interrupted: the app or machine stopped during a run → banner "Interrupted at 14:31" with Inspect worktrees, then Resume (PAT-9)
S3: state frozen: graduated → "Frozen at proto-v0.9.0"; no controls; the queue is read-only (UXR-VIBE-002)
S4: state empty: no entries → "Nothing queued" with Prompt a change
S5: state failed: an entry failed → row in red with the reason; the Inbox gains a row if the reason is clarification
I1: entry: ⌘2, the prototype in the sidebar, or the deep link `vibeitout://open?project=…&id=#41` (APP-7)
I2: Play runs the next planned entry in a fresh runner session; the dock gains the tab "Runner · #41" (SCR-SESS-01)
I3: A five-line status strip shows state, queue, health, audit and changes; each line links to the queue, Health or Site (UC-VIBE-09)
A1: Rows are read as "Issue 41, shot list sorted by scene, in progress, milestone S1"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Prototype window: Run view", id: "SCR-VIBE-01", device: .desktop, chrome: "none")

SIOWindow(app: "VibeItOut", context: "ShotList-Prototype", views: ["Prompt", "Run", "Site", "Health"], view: "Run", role: "Prototyper", selection: "ShotList-Prototype", inbox: 1) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Run").font(.title2)
      Pill(text: "playing", tint: "#2f9e44")
      Text("run r7 · since 14:02").font(.caption).foregroundStyle(.secondary)
      Spacer()
      HStack(spacing: 6) {
        Button("Play", systemImage: "play.fill")
        Button("Pause", systemImage: "pause.fill")
        Button("Stop", systemImage: "stop.fill")
      }.id("E2")
      Pill(text: "code: yellow", tint: "#f08c00").id("E3")
    }
    List {
      Row("#41 Shot list sorted by scene", subtitle: "S1: Core list · implementer working", detail: "in-progress").selected()
      Row("#42 Add a shot with a drag handle", subtitle: "S1: Core list · waits for #41", detail: "waiting")
      Row("#43 Export to CSV", subtitle: "S2: Export · planned", detail: "planned")
      Row("#40 Empty state for a new list", subtitle: "S1: Core list · finished 13:48", detail: "done")
      Row("#44 Filter by crew member", subtitle: "S2: Export · needs an answer", detail: "failed")
    }
    .id("E1")
    VStack(alignment: .leading, spacing: 4) {
      Text("Held back while code health is red").font(.headline)
      Text("None now. Features wait here with the reason when code health turns red; refactor issues still run.").font(.caption).foregroundStyle(.secondary)
    }
    .padding(8).border(.separator).cornerRadius(6).id("E4")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#41 in progress").font(.headline)
    IDChip(id: "#41")
    Text("Runner: prototype-implementer, fresh session").font(.caption)
    Text("Floors: tests · docs check · commit trailers").font(.caption).foregroundStyle(.secondary)
    Button("Open the runner").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 280).id("E5")
} terminal: {
  AgentDock(tabs: ["Chat", "Runner · #41", "Terminal"], lines: ["⏺ vio run next  → #41 handed to a fresh prototype-implementer", "⏺ swift test --filter ShotListTests", "  ✓ 9 passed", "⏺ vio commit 41 --summary \"Sort shots by scene\""])
}
<!-- file: prose.md -->
The Run view: the queue, the run controls, the health chip and the runner's session in the dock.
