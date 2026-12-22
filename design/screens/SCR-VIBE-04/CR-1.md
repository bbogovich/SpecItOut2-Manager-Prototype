---
id: SCR-VIBE-04.CR-1
target: SCR-VIBE-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 86ee4054163b
to: 82e0ffbedb18
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Health and audit", id: "SCR-VIBE-04", device: .desktop, chrome: "none")
+@Screen(title: "Health and audit", id: "SCR-VIBE-04", device: .desktop, chrome: "macos")
 
@@ -14,3 +14,3 @@
     }
-    .id("E1")
+    .id("E1").callout(1)
     VStack(alignment: .leading, spacing: 4) {
@@ -22,5 +22,5 @@
     }
-    .id("E2")
+    .id("E2").callout(2)
     HStack(spacing: 8) {
-      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3")
+      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3").callout(3)
       Text("Files an audit issue, corrects documents, queues refactors.").font(.caption).foregroundStyle(.secondary)
@@ -37,3 +37,3 @@
   }
-  .padding(10).frame(width: 260).id("E4")
+  .padding(10).frame(width: 260).id("E4").callout(4)
 } terminal: {
```
