---
id: DLG-SESS-02
title: Permission request card
status: active
version: 0.1.0
rev: 0
maturity: draft
area: SESS
kind: Popover
serves: [F-SESS-3]
satisfies: [F-SESS-3.AC3, F-SESS-3.AC4]
uses: [PAT-2, ST-6]
over: SCR-SESS-01
source: [SRC-9#permission-cards]
hash: aa25fd7629ae
pins: [definition@0.2.0]
---

E1: Tool | the tool name in the request | read-only
E2: Command | the exact command or arguments in the request | read-only, monospaced; never truncated, scrolls if long
E3: Decision | the person's choice | Allow once answers this request; Allow always answers it and the matching rule; Deny refuses; each is one click and nothing else is sent
E4: Transport note | the session's transport | "Chat transport only"; in a terminal session this card does not exist and the prompt stays in the terminal (UXR-SESS-001)
S1: state pending: the request waits → the card stays in the chat; the session's dot is amber
S2: state decided: the person chose → the card shows the choice and the time
S3: state expired: the session ended before the decision → the card is grayed with "Session ended"
I1: entry: shown inline in a chat session's transcript when the agent asks for a permission
I2: Return is not bound to any button; the person must choose
A1: The card is announced with tool and command; the buttons are in reading order
<!-- file: mockup.mockitdown -->
import SwiftUI
import "sio/shell"
@Screen(title: "Permission request card", id: "DLG-SESS-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack(spacing: 6) { Icon(name: "lock.fill").foregroundStyle("#f08c00"); Text("Implementer asks to run a tool").font(.headline) }
  HStack { Text("Tool").frame(width: 70).foregroundStyle(.secondary); Text("Bash").font(.callout).monospaced() }.id("E1")
  Text("swift test --filter IssueQueueTests").font(.callout).monospaced().padding(8).background("#f1f3f5").cornerRadius(6).id("E2")
  Text("In ~/Projects/CallSheet/CallSheet-macOS · for issue #41").font(.caption).foregroundStyle(.secondary)
  HStack { Button("Allow once").buttonStyle(.borderedProminent); Button("Allow always"); Button("Deny") }.id("E3")
  Text("Chat transport only. In a terminal session this prompt stays in the terminal.").font(.caption).foregroundStyle(.secondary).id("E4")
}
.padding(14).frame(width: 520).border("#f08c00").cornerRadius(8)
<!-- file: prose.md -->
Only the chat transport has this card. It shows what the agent wants to run and passes on the person's choice. In a terminal session, the person answers in the terminal.
