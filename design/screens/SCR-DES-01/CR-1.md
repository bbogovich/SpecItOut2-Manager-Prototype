---
id: SCR-DES-01.CR-1
target: SCR-DES-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 0dc89078dd8c
to: afaa7760da18
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Feature design workspace", id: "SCR-DES-01", device: .desktop, chrome: "none")
+@Screen(title: "Feature design workspace", id: "SCR-DES-01", device: .desktop, chrome: "macos")
 
@@ -14,3 +14,3 @@
     }
-    .frame(width: 260).id("E1")
+    .frame(width: 260).id("E1").callout(1)
     VStack(alignment: .leading, spacing: 8) {
@@ -18,3 +18,3 @@
       Text("Acceptance criteria").font(.caption).foregroundStyle(.secondary)
-      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).id("E2")
+      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).id("E2").callout(2)
       Text("Designs").font(.headline)
@@ -24,6 +24,6 @@
       }
-      .id("E3")
+      .id("E3").callout(3)
       Text("Pending design issues").font(.headline)
       Row("#57 Show affected crew when a call time changes", subtitle: "ready · ux-designer agent")
-        .id("E4")
+        .id("E4").callout(4)
     }
@@ -39,3 +39,3 @@
   }
-  .padding(10).frame(width: 260).id("E5")
+  .padding(10).frame(width: 260).id("E5").callout(5)
 } terminal: {
```
