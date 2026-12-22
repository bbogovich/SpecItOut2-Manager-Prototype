---
id: DLG-COR-01.CR-3
target: DLG-COR-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 9d0488bf1050
to: edda0f678248
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -27,3 +27,3 @@
     Button("Cancel")
-    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
+    Button("Record diagnosis").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
   }
```
