---
id: SCR-ARC-01.CR-2
target: SCR-ARC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 12811ce10639
to: 8c77daf06599
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,4 +14,4 @@
     }
-    .id("E1").callout(1)
-    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+    .id("E1").callout(1, alignment: .topTrailing)
+    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
   }
@@ -25,3 +25,3 @@
   }
-  .padding(10).frame(width: 280).id("E2").callout(2)
+  .padding(10).frame(width: 280).id("E2").callout(2, alignment: .topTrailing)
 } terminal: {
```
