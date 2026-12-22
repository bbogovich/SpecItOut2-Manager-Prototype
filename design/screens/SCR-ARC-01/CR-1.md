---
id: SCR-ARC-01.CR-1
target: SCR-ARC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 1b52dfdd0ae7
to: 12811ce10639
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Architect queue", id: "SCR-ARC-01", device: .desktop, chrome: "none")
+@Screen(title: "Architect queue", id: "SCR-ARC-01", device: .desktop, chrome: "macos")
 
@@ -14,4 +14,4 @@
     }
-    .id("E1")
-    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary).id("E3")
+    .id("E1").callout(1)
+    Text("Open in SpecItOut for Product Owner gates").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
   }
@@ -25,3 +25,3 @@
   }
-  .padding(10).frame(width: 280).id("E2")
+  .padding(10).frame(width: 280).id("E2").callout(2)
 } terminal: {
```
