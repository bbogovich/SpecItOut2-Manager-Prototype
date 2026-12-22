---
id: SCR-COR-01.CR-3
target: SCR-COR-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 67a5697fb9e3
to: fd9bf8e83a43
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -36,3 +36,3 @@
     }.id("E4").callout(4, alignment: .topTrailing)
-    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing)
+    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top)
   }.padding(10).frame(width: 300)
```
