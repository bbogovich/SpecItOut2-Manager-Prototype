---
id: SCR-ARC-04.CR-1
target: SCR-ARC-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 7ee6dbd268e9
to: 11d0afca5f54
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Architect review", id: "SCR-ARC-04", device: .desktop, chrome: "none")
+@Screen(title: "Architect review", id: "SCR-ARC-04", device: .desktop, chrome: "macos")
 
@@ -12,3 +12,3 @@
     }
-    .id("E1")
+    .id("E1").callout(1)
     VStack(alignment: .leading, spacing: 4) {
@@ -18,3 +18,3 @@
     }
-    .id("E2")
+    .id("E2").callout(2)
     VStack(alignment: .leading, spacing: 4) {
@@ -24,4 +24,4 @@
     }
-    .id("E3")
-    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4") }
+    .id("E3").callout(3)
+    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4").callout(4) }
     Spacer()
@@ -35,3 +35,3 @@
   }
-  .padding(10).frame(width: 260).id("E5")
+  .padding(10).frame(width: 260).id("E5").callout(5)
 } terminal: {
```
