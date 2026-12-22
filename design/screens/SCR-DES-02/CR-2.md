---
id: SCR-DES-02.CR-2
target: SCR-DES-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: e43be78886e0
to: c6eb7f1d80f4
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,3 +10,3 @@
       Spacer()
-      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).id("E1").callout(1)
+      Picker("Mode", selection: "Side by side") { Text("Side by side"); Text("Overlay"); Text("Text difference") }.pickerStyle(.segmented).id("E1").callout(1, alignment: .topTrailing)
     }
@@ -22,5 +22,5 @@
     }
-    .id("E2").callout(2)
-    Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3").callout(3)
-    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4").callout(4) }
+    .id("E2").callout(2, alignment: .topTrailing)
+    Pill(text: "Base moved: current is now 0.3.2. Showing three-way.", tint: "#f08c00").id("E3").callout(3, alignment: .topTrailing)
+    HStack { Button("Comment"); Spacer(); Button("Submit change").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
     Spacer()
@@ -35,3 +35,3 @@
   }
-  .padding(10).frame(width: 260).id("E5").callout(5)
+  .padding(10).frame(width: 260).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
