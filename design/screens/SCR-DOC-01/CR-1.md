---
id: SCR-DOC-01.CR-1
target: SCR-DOC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: c2ec62c19c85
to: b4f38901e35f
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Documentation site viewer — SpecItOut", id: "SCR-DOC-01", device: .desktop, chrome: "none")
+@Screen(title: "Documentation site viewer — SpecItOut", id: "SCR-DOC-01", device: .desktop, chrome: "macos")
 
@@ -13,3 +13,3 @@
     }
-    .padding(8).id("E1")
+    .padding(8).id("E1").callout(1)
     Divider()
@@ -23,7 +23,7 @@
       }
-      .padding(8).frame(width: 150).id("E2")
+      .padding(8).frame(width: 150).id("E2").callout(2)
       VStack(alignment: .leading, spacing: 8) {
         Text("Call times").font(.title2)
-        Text("A call time is the hour a department must be on set. It is entered per department and per shooting day.").padding(6).background("#e6fcf5").id("E3")
-        Text("Changing a call time notifies every member of the department within one minute.").padding(6).background("#fff4e0").border("#f08c00").id("E4")
+        Text("A call time is the hour a department must be on set. It is entered per department and per shooting day.").padding(6).background("#e6fcf5").id("E3").callout(3)
+        Text("Changing a call time notifies every member of the department within one minute.").padding(6).background("#fff4e0").border("#f08c00").id("E4").callout(4)
         Text("The grid shows one row per department.")
@@ -38,3 +38,3 @@
       }
-      .padding(8).frame(width: 240).id("E5")
+      .padding(8).frame(width: 240).id("E5").callout(5)
     }
```
