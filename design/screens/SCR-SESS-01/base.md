---
id: SCR-SESS-01
title: Agent dock
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
kind: Pane
serves: [F-SESS-1, F-SESS-2, F-SESS-3, F-SESS-5]
satisfies: [F-SESS-1.AC2, F-SESS-2.AC1, F-SESS-2.AC2, F-SESS-3.AC1, F-SESS-3.AC2, F-SESS-3.AC3, F-SESS-5.AC1]
uses: [PAT-2, APP-6, ST-6]
source: [SRC-2#SCR-SHELL-05, SRC-8#terminals, SRC-9#sessions, SRC-9#awaiting]
hash: d298deaa064c
pins: [definition@0.2.0]
---

E1: Session tabs | one tab per session of the workspace, from the core's session registry | a dot per tab: working green, waiting for you amber and flashing, idle gray, failed red; hollow when the state is estimated; Show/⌃` toggles the dock; ⌘1…⌘9 with ⌃ selects a tab; a tab of an ended session shows "Ended"
E2: Session header | project, issue chip, model, elapsed, tokens and cost of the selected session | Stop ends the session after a confirmation when it is working (UC-SESS-05); a click on the issue chip opens the item; cost appears only when pricing is configured
E3: Terminal | the agent's own terminal, `claude` running in the project folder | all keyboard input goes to the process; the app sends nothing but the person's typing; prompts of trust and permission stay here
E4: Waiting banner | the session's hook state | shown only while the state is waiting: "Waiting for you. Answer in the terminal below" (or trust, or question); clears when the session works again
E5: New session | the project of the current view | opens Start agent session (DLG-SESS-01)
S1: state empty: no sessions → "No agents running" with Start agent…
S2: state waiting: a session is waiting for the person → its tab flashes, the banner shows (UC-SESS-03)
S3: state estimated: hooks are not reporting → its dot is hollow and the header says "state estimated from output"
S4: state ended: the process exited → the tab keeps the transcript read-only with the result line and Restart…
S5: state trust pending: the folder is not trusted → "Waiting for you to answer Claude's trust question in the terminal"; no prompt is sent to it
S6: state stalled: working but silent for the stall time → warning mark and "no activity for 12 min"
I1: entry: ⌃` from any view of any app; Agents in the sidebar; a click on a waiting row of the inbox (SCR-SHELL-06)
I2: A tab is selected by click or ⌃⌘ + number; ⌘W closes a tab: an idle or ended session closes, a working one asks (UC-SESS-05)
I3: Dragging the divider resizes the dock; its height and open state are remembered per app
I4: Clicking Show in Agents (SCR-SESS-02) opens the dock on that session
A1: A tab is read as "Implementer, issue 41, working"; a waiting tab as "Run, ShotList, waiting for you"; the banner is an alert announced once when it appears
A2: State is never colour alone: each dot has a shape or a text in the tooltip and the Agents list
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Agent dock", id: "SCR-SESS-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 0) {
  HStack(spacing: 6) {
    HStack(spacing: 5) { Circle().fill("#2f9e44").frame(width: 8, height: 8); Text("Implementer · #41").font(.caption) }.padding(.horizontal, 8).padding(.vertical, 3).border("#2f9e44").cornerRadius(5)
    HStack(spacing: 5) { Circle().fill("#f08c00").frame(width: 8, height: 8); Text("Run · ShotList").font(.caption).bold() }.padding(.horizontal, 8).padding(.vertical, 3).background("#fff4e0").border("#f08c00").cornerRadius(5)
    HStack(spacing: 5) { Circle().fill("#adb5bd").frame(width: 8, height: 8); Text("Reviewer · F-12").font(.caption) }.padding(.horizontal, 8).padding(.vertical, 3).border(.separator).cornerRadius(5)
    HStack(spacing: 5) { Circle().fill("#e03131").frame(width: 8, height: 8); Text("Spec author · F-14").font(.caption) }.padding(.horizontal, 8).padding(.vertical, 3).border(.separator).cornerRadius(5)
    Button("New session", systemImage: "plus")
    Spacer()
    Text("⌃`").font(.caption).foregroundStyle(.secondary)
  }
  .padding(6)
  .id("E1")
  Divider()
  HStack(spacing: 8) {
    Text("Run · ShotList").font(.headline)
    IDChip(id: "#12")
    Text("ShotList-Prototype").font(.caption).foregroundStyle(.secondary)
    Text("opus").font(.caption).foregroundStyle(.secondary)
    Text("elapsed 18 min").font(.caption).foregroundStyle(.secondary)
    Text("84k tokens · $1.42").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Stop", systemImage: "stop.fill")
  }
  .padding(8)
  .id("E2")
  HStack(spacing: 8) {
    Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00")
    Text("Waiting for you. Claude asks for permission to run a command; answer in the terminal below.").font(.callout)
    Spacer()
  }
  .padding(8).background("#fff4e0")
  .id("E4")
  Terminal(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"])
    .id("E3")
}
.frame(width: 900)
<!-- file: prose.md -->
The dock is where an agent is worked with. It holds one tab per session of the workspace, so a session started in one app can be picked up in another. It replaces the single terminal drawer of the first design.
