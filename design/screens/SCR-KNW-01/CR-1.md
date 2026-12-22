---
id: SCR-KNW-01.CR-1
target: SCR-KNW-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 4d3787b4fd28
to: 9aa062a4942a
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Vault monitor — SpecItOut", id: "SCR-KNW-01", device: .desktop, chrome: "none")
+@Screen(title: "Vault monitor — SpecItOut", id: "SCR-KNW-01", device: .desktop, chrome: "macos")
 
@@ -13,3 +13,3 @@
     }
-    .padding(8).border(.separator).id("E1")
+    .padding(8).border(.separator).id("E1").callout(1)
     Text("Queries").font(.headline)
@@ -19,3 +19,3 @@
     }
-    .id("E2")
+    .id("E2").callout(2)
   }
@@ -24,3 +24,3 @@
   VStack(alignment: .leading, spacing: 6) { Text("Curator").font(.headline); Text("3 dangling links · 2 duplicates").font(.callout); Text("Vault text is reference data.").font(.caption).foregroundStyle(.secondary) }
-  .padding(10).frame(width: 280).id("E3")
+  .padding(10).frame(width: 280).id("E3").callout(3)
 } terminal: {
```
