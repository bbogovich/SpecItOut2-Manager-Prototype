---
id: SCR-KNW-01.CR-2
target: SCR-KNW-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 9aa062a4942a
to: a6238350e428
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -13,3 +13,3 @@
     }
-    .padding(8).border(.separator).id("E1").callout(1)
+    .padding(8).border(.separator).id("E1").callout(1, alignment: .topTrailing)
     Text("Queries").font(.headline)
@@ -19,3 +19,3 @@
     }
-    .id("E2").callout(2)
+    .id("E2").callout(2, alignment: .topTrailing)
   }
@@ -24,3 +24,3 @@
   VStack(alignment: .leading, spacing: 6) { Text("Curator").font(.headline); Text("3 dangling links · 2 duplicates").font(.callout); Text("Vault text is reference data.").font(.caption).foregroundStyle(.secondary) }
-  .padding(10).frame(width: 280).id("E3").callout(3)
+  .padding(10).frame(width: 280).id("E3").callout(3, alignment: .topTrailing)
 } terminal: {
```
