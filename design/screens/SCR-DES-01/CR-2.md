---
id: SCR-DES-01.CR-2
target: SCR-DES-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: afaa7760da18
to: 1b53b7ca8857
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
     }
-    .frame(width: 260).id("E1").callout(1)
+    .frame(width: 260).id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 8) {
@@ -18,3 +18,3 @@
       Text("Acceptance criteria").font(.caption).foregroundStyle(.secondary)
-      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).id("E2").callout(2)
+      Text("AC1 A call time can be set for each department · AC2 Changing one shows who is affected").font(.callout).id("E2").callout(2, alignment: .topTrailing)
       Text("Designs").font(.headline)
@@ -24,6 +24,6 @@
       }
-      .id("E3").callout(3)
+      .id("E3").callout(3, alignment: .topTrailing)
       Text("Pending design issues").font(.headline)
       Row("#57 Show affected crew when a call time changes", subtitle: "ready · ux-designer agent")
-        .id("E4").callout(4)
+        .id("E4").callout(4, alignment: .topTrailing)
     }
@@ -39,3 +39,3 @@
   }
-  .padding(10).frame(width: 260).id("E5").callout(5)
+  .padding(10).frame(width: 260).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
