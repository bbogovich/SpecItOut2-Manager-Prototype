---
id: SCR-VIBE-04.CR-2
target: SCR-VIBE-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 82e0ffbedb18
to: 523704abeb74
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
     }
-    .id("E1").callout(1)
+    .id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -22,5 +22,5 @@
     }
-    .id("E2").callout(2)
+    .id("E2").callout(2, alignment: .topTrailing)
     HStack(spacing: 8) {
-      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3").callout(3)
+      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing)
       Text("Files an audit issue, corrects documents, queues refactors.").font(.caption).foregroundStyle(.secondary)
@@ -37,3 +37,3 @@
   }
-  .padding(10).frame(width: 260).id("E4").callout(4)
+  .padding(10).frame(width: 260).id("E4").callout(4, alignment: .topTrailing)
 } terminal: {
```
