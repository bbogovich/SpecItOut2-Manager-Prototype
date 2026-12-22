---
id: SCR-INIT-01.CR-1
target: SCR-INIT-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 6a35b4c3c3ee
to: ad4507f627ec
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Initialize wizard and dry run", id: "SCR-INIT-01", device: .fit, chrome: "none")
+@Screen(title: "Initialize wizard and dry run", id: "SCR-INIT-01", device: .fit, chrome: "macos")
 
@@ -26,3 +26,3 @@
   }
-  .padding(14).frame(width: 230).id("E1")
+  .padding(14).frame(width: 230).id("E1").callout(1)
   Divider()
@@ -36,3 +36,3 @@
     }
-    .id("E2").ref("F-INIT-1.AC3")
+    .id("E2").callout(2).ref("F-INIT-1.AC3")
     Text("sio init --name CallSheet --layout federated --dir ~/Projects/CallSheet --design yes --impl-kind app --lang swift --platform macos --template swift-app").font(.caption).monospaced().foregroundStyle(.secondary)
@@ -45,3 +45,3 @@
     }
-    .frame(height: 220).id("E3").ref("F-INIT-1.AC2")
+    .id("E3").callout(3).ref("F-INIT-1.AC2")
     HStack {
@@ -49,4 +49,4 @@
       Spacer()
-      Button("Back").id("E4")
-      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").ref("F-INIT-1.AC1")
+      Button("Back").id("E4").callout(4)
+      Button("Confirm and apply…").buttonStyle(.borderedProminent).id("E5").callout(5).ref("F-INIT-1.AC1")
     }
@@ -55,2 +55,2 @@
 }
-.frame(width: 880)
+.frame(width: 920)
```
