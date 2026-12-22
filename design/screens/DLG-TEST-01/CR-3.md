---
id: DLG-TEST-01.CR-3
target: DLG-TEST-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 2dcff174401e
to: 604e3c03cdda
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -27,3 +27,3 @@
     Button("Cancel")
-    Button("File bug").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing)
+    Button("File bug").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top)
   }
```
