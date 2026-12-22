---
id: SCR-SESS-02
title: Agents and session detail
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
kind: View
serves: [F-SESS-2, F-SESS-1, F-SESS-5]
satisfies: [F-SESS-2.AC4, F-SESS-1.AC1, F-SESS-5.AC2]
uses: [PAT-2, APP-6, ST-6]
source: [SRC-2#SCR-IMPL-03, SRC-9#sessions-list]
hash: 302c1ff4d917
pins: [definition@0.2.0]
---

E1: Sessions table | every session of the workspace, from every app and project | columns state, app, project, task, since, tokens; sortable; a waiting row flashes; rows from another app show the app that hosts it
E2: Session inspector | the selected session's last hook events, model, tokens and cost, transcript path | read-only; events are the hook reports, not screen text
E3: Actions | the selected session | Show attaches the dock to it (UC-SESS-04); Stop ends it after a confirmation (UC-SESS-05); Transcript opens it read-only (UC-SESS-06)
E4: State filter | the four states and "Waiting for you" | narrows the table; "Waiting for you" is remembered with the acting role
S1: state empty: no sessions → "No agents running" with Start agent…
S2: state estimated: hooks are not reporting for a row → its dot is hollow, "estimated"
S3: state host gone: the app that hosts a session quit while it keeps running → the row says "Running without a window" (UXQ-2)
S4: state stale: the registry cannot be read → banner naming the failed command with Retry and Show log (DLG-CMN-04)
I1: entry: Agents in the sidebar (⌥⌘G); "Agents" in the Library of SpecItOut; Show in Agents from the dock
I2: Return or double-click on a row is Show
I3: Delete is Stop; it always asks first
A1: Rows are read as "Waiting for you, VibeItOut, ShotList-Prototype, Run on issue 12, two minutes"
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Agents and session detail — SpecItOut", id: "SCR-SESS-02", device: .desktop, chrome: "none")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Solo", selection: "Agents") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Agents in this workspace").font(.title2); Spacer(); Picker("State", selection: "All") { Text("All"); Text("Waiting for you"); Text("Working") }.pickerStyle(.segmented); Button("Start agent…", systemImage: "plus").buttonStyle(.borderedProminent) }
    Table {
      TableRow { Text("State").bold(); Text("App").bold(); Text("Project").bold(); Text("Task").bold(); Text("Since").bold(); Text("Tokens").bold() }
      TableRow { SessionRow(name: "Waiting", state: "waiting"); Text("VibeItOut"); Text("ShotList-Prototype"); Text("Run · #12 shot grid"); Text("2 min"); Text("84k") }
      TableRow { SessionRow(name: "Working", state: "working"); Text("BuildItOut"); Text("CallSheet-macOS"); Text("Implementer · #41"); Text("18 min"); Text("212k") }
      TableRow { SessionRow(name: "Idle", state: "idle"); Text("SpecItOut"); Text("CallSheet Definition"); Text("Reviewer · F-12"); Text("6 min"); Text("31k") }
      TableRow { SessionRow(name: "Failed", state: "failed"); Text("SpecItOut"); Text("CallSheet-Spec"); Text("Spec author · F-14"); Text("1 h"); Text("57k") }
    }
    .id("E1")
    HStack { Button("Show", systemImage: "arrow.right").buttonStyle(.borderedProminent); Button("Stop", systemImage: "stop.fill"); Button("Transcript", systemImage: "doc.text"); Spacer(); Text("Hosted by VibeItOut · started 14:02 · hooks reporting").font(.caption).foregroundStyle(.secondary) }
    .id("E3")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Run · #12 shot grid").font(.headline)
    HStack { IDChip(id: "#12"); Pill(text: "waiting for you", tint: "#f08c00") }
    Text("Last events").font(.subheadline)
    Text("14:19 PreToolUse Bash vio commit 12").font(.caption).monospaced()
    Text("14:19 Notification permission_prompt").font(.caption).monospaced()
    Text("Model opus · 84k tokens · $1.42").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 300).id("E2")
} terminal: {
  AgentDock(tabs: ["Run · ShotList", "Implementer · #41"], lines: ["⏺ Waiting for permission to run: vio commit 12 …"])
}
<!-- file: prose.md -->
The list of all agent sessions of the workspace across apps. It answers who works, who waits for me and what each has used. It replaces the sessions page of the first design.
