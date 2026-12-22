---
id: SCR-IMPL-01.CR-1
target: SCR-IMPL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 09f32db46cad
to: b500040c17aa
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Queue by work item — BuildItOut", id: "SCR-IMPL-01", device: .desktop, chrome: "none")
+@Screen(title: "Queue by work item — BuildItOut", id: "SCR-IMPL-01", device: .desktop, chrome: "macos")
 
@@ -13,3 +13,3 @@
         Button("Start queue", systemImage: "forward.fill").buttonStyle(.borderedProminent)
-      }.id("E4")
+      }.id("E4").callout(4)
     }
@@ -18,3 +18,3 @@
       Text("Next: answer #57 on F-12, then run #41").font(.callout)
-    }.padding(6).border(.separator).cornerRadius(6).id("E6")
+    }.padding(6).border(.separator).cornerRadius(6).id("E6").callout(6)
     VStack(alignment: .leading, spacing: 6) {
@@ -27,3 +27,3 @@
       List {
-        Row("#40 Add call-time model", subtitle: "R-CAL-004 · high · wave 1", detail: "done").id("E2")
+        Row("#40 Add call-time model", subtitle: "R-CAL-004 · high · wave 1", detail: "done").id("E2").callout(2)
         Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · high · wave 2 · in-progress, session running", detail: "Open session").selected()
@@ -32,3 +32,3 @@
       }
-    }.id("E1")
+    }.id("E1").callout(1)
     VStack(alignment: .leading, spacing: 6) {
@@ -39,3 +39,3 @@
       }
-      Text("Batch of 4 issues filed by queue-analyst, not accepted").font(.callout).padding(6).border(.separator).cornerRadius(6).id("E3")
+      Text("Batch of 4 issues filed by queue-analyst, not accepted").font(.callout).padding(6).border(.separator).cornerRadius(6).id("E3").callout(3)
     }
@@ -44,3 +44,3 @@
       HStack(spacing: 8) { Text("#61 Crew photo upload fails"); Pill(text: "triage", tint: "#868e96"); Spacer(); Button("Triage") }
-    }.id("E5")
+    }.id("E5").callout(5)
   }
```
