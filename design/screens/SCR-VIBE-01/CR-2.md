---
id: SCR-VIBE-01.CR-2
target: SCR-VIBE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 67717745b76a
to: b751df47d677
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,4 +15,4 @@
         Button("Stop", systemImage: "stop.fill")
-      }.id("E2").callout(2)
-      Pill(text: "code: yellow", tint: "#f08c00").id("E3").callout(3)
+      }.id("E2").callout(2, alignment: .topTrailing)
+      Pill(text: "code: yellow", tint: "#f08c00").id("E3").callout(3, alignment: .topTrailing)
     }
@@ -25,3 +25,3 @@
     }
-    .id("E1").callout(1)
+    .id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -30,3 +30,3 @@
     }
-    .padding(8).border(.separator).cornerRadius(6).id("E4").callout(4)
+    .padding(8).border(.separator).cornerRadius(6).id("E4").callout(4, alignment: .topTrailing)
   }
@@ -41,3 +41,3 @@
   }
-  .padding(10).frame(width: 280).id("E5").callout(5)
+  .padding(10).frame(width: 280).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
