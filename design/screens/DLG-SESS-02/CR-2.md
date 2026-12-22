---
id: DLG-SESS-02.CR-2
target: DLG-SESS-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: c61d438a04de
to: 0033d60943d7
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,7 +6,7 @@
   HStack(spacing: 6) { Icon(name: "lock.fill").foregroundStyle("#f08c00"); Text("Implementer asks to run a tool").font(.headline) }
-  HStack { Text("Tool").frame(width: 70).foregroundStyle(.secondary); Text("Bash").font(.callout).monospaced() }.id("E1").callout(1)
-  Text("swift test --filter IssueQueueTests").font(.callout).monospaced().padding(8).background("#f1f3f5").cornerRadius(6).id("E2").callout(2)
+  HStack { Text("Tool").frame(width: 70).foregroundStyle(.secondary); Text("Bash").font(.callout).monospaced() }.id("E1").callout(1, alignment: .topTrailing)
+  Text("swift test --filter IssueQueueTests").font(.callout).monospaced().padding(8).background("#f1f3f5").cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
   Text("In ~/Projects/CallSheet/CallSheet-macOS · for issue #41").font(.caption).foregroundStyle(.secondary)
-  HStack { Button("Allow once").buttonStyle(.borderedProminent); Button("Allow always"); Button("Deny") }.id("E3").callout(3)
-  Text("Chat transport only. In a terminal session this prompt stays in the terminal.").font(.caption).foregroundStyle(.secondary).id("E4").callout(4)
+  HStack { Button("Allow once").buttonStyle(.borderedProminent); Button("Allow always"); Button("Deny") }.id("E3").callout(3, alignment: .topTrailing)
+  Text("Chat transport only. In a terminal session this prompt stays in the terminal.").font(.caption).foregroundStyle(.secondary).id("E4").callout(4, alignment: .topTrailing)
 }
```
