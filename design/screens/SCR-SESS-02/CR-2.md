---
id: SCR-SESS-02.CR-2
target: SCR-SESS-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: f02f685448f7
to: 5319c61319ce
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,5 +14,5 @@
     }
-    .id("E1").callout(1)
+    .id("E1").callout(1, alignment: .topTrailing)
     HStack { Button("Show", systemImage: "arrow.right").buttonStyle(.borderedProminent); Button("Stop", systemImage: "stop.fill"); Button("Transcript", systemImage: "doc.text"); Spacer(); Text("Hosted by VibeItOut · started 14:02 · hooks reporting").font(.caption).foregroundStyle(.secondary) }
-    .id("E3").callout(3)
+    .id("E3").callout(3, alignment: .topTrailing)
   }
@@ -28,3 +28,3 @@
   }
-  .padding(10).frame(width: 300).id("E2").callout(2)
+  .padding(10).frame(width: 300).id("E2").callout(2, alignment: .topTrailing)
 } terminal: {
```
