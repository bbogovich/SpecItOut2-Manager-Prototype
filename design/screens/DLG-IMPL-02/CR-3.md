---
id: DLG-IMPL-02.CR-3
target: DLG-IMPL-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 2791235f80f6
to: c0c3ceb9b6b1
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -22,3 +22,3 @@
     Button("Cancel")
-    Button("Send answer").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
+    Button("Send answer").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
   }
```
