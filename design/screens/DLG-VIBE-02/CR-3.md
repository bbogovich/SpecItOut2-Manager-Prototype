---
id: DLG-VIBE-02.CR-3
target: DLG-VIBE-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: b1b787abf881
to: 762816b638eb
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -28,3 +28,3 @@
   Text("The prototype stays frozen and is never converted.").font(.caption)
-  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
+  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
 }
```
