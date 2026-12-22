---
id: SCR-DES-02.CR-1
target: SCR-DES-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: d1ba4e599c29
to: e43be78886e0
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Revision compare", id: "SCR-DES-02", device: .desktop, chrome: "none")
+@Screen(title: "Revision compare", id: "SCR-DES-02", device: .desktop, chrome: "macos")
 
@@ -10,3 +10,3 @@
       Spacer()
-      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).id("E1")
+      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).id("E1").callout(1)
     }
@@ -22,5 +22,5 @@
     }
-    .id("E2")
-    Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3")
-    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4") }
+    .id("E2").callout(2)
+    Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3").callout(3)
+    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4").callout(4) }
     Spacer()
@@ -35,3 +35,3 @@
   }
-  .padding(10).frame(width: 260).id("E5")
+  .padding(10).frame(width: 260).id("E5").callout(5)
 } terminal: {
```
