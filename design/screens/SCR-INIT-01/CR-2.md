---
id: SCR-INIT-01.CR-2
target: SCR-INIT-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: ad4507f627ec
to: 7a8f7637e17c
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -26,3 +26,3 @@
   }
-  .padding(14).frame(width: 230).id("E1").callout(1)
+  .padding(14).frame(width: 230).id("E1").callout(1, alignment: .topTrailing)
   Divider()
@@ -36,3 +36,3 @@
     }
-    .id("E2").callout(2).ref("F-INIT-1.AC3")
+    .id("E2").callout(2, alignment: .topTrailing).ref("F-INIT-1.AC3")
     Text("sio init --name CallSheet --layout federated --dir ~/Projects/CallSheet --design yes --impl-kind app --lang swift --platform macos --template swift-app").font(.caption).monospaced().foregroundStyle(.secondary)
@@ -45,3 +45,3 @@
     }
-    .id("E3").callout(3).ref("F-INIT-1.AC2")
+    .id("E3").callout(3, alignment: .topTrailing).ref("F-INIT-1.AC2")
     HStack {
@@ -49,4 +49,4 @@
       Spacer()
-      Button("Back").id("E4").callout(4)
-      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").callout(5).ref("F-INIT-1.AC1")
+      Button("Back").id("E4").callout(4, alignment: .topTrailing)
+      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing).ref("F-INIT-1.AC1")
     }
```
