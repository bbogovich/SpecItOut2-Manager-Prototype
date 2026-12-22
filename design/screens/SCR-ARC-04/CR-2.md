---
id: SCR-ARC-04.CR-2
target: SCR-ARC-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 11d0afca5f54
to: 3825c2ecea94
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
     }
-    .id("E1").callout(1)
+    .id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -18,3 +18,3 @@
     }
-    .id("E2").callout(2)
+    .id("E2").callout(2, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -24,4 +24,4 @@
     }
-    .id("E3").callout(3)
-    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4").callout(4) }
+    .id("E3").callout(3, alignment: .topTrailing)
+    HStack { Button("Open in Architecture"); Spacer(); Button("Send feedback…"); Button("Approve requirements…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
     Spacer()
@@ -35,3 +35,3 @@
   }
-  .padding(10).frame(width: 260).id("E5").callout(5)
+  .padding(10).frame(width: 260).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
