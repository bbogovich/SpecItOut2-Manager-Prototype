---
id: SCR-SPEC-02.CR-3
target: SCR-SPEC-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 63ed30da8b17
to: 2d1cdd4093b8
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -28,3 +28,3 @@
     Text("R-CAL-011 call time copy (new)").font(.caption)
-    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing)
+    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top)
   }
```
