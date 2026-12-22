---
id: DLG-IMPL-01.CR-3
target: DLG-IMPL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: a0cb3b776788
to: 7a9101a71e3b
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -20,3 +20,3 @@
     Button("Cancel")
-    Button("Accept batch").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing)
+    Button("Accept batch").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top)
   }
```
