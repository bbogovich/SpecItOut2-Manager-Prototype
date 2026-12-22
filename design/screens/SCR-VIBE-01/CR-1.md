---
id: SCR-VIBE-01.CR-1
target: SCR-VIBE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 73f5cbd9707a
to: 67717745b76a
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Prototype window: Run view", id: "SCR-VIBE-01", device: .desktop, chrome: "none")
+@Screen(title: "Prototype window: Run view", id: "SCR-VIBE-01", device: .desktop, chrome: "macos")
 
@@ -15,4 +15,4 @@
         Button("Stop", systemImage: "stop.fill")
-      }.id("E2")
-      Pill(text: "code: yellow", tint: "#f08c00").id("E3")
+      }.id("E2").callout(2)
+      Pill(text: "code: yellow", tint: "#f08c00").id("E3").callout(3)
     }
@@ -25,3 +25,3 @@
     }
-    .id("E1")
+    .id("E1").callout(1)
     VStack(alignment: .leading, spacing: 4) {
@@ -30,3 +30,3 @@
     }
-    .padding(8).border(.separator).cornerRadius(6).id("E4")
+    .padding(8).border(.separator).cornerRadius(6).id("E4").callout(4)
   }
@@ -41,3 +41,3 @@
   }
-  .padding(10).frame(width: 280).id("E5")
+  .padding(10).frame(width: 280).id("E5").callout(5)
 } terminal: {
```
