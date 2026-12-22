---
id: SCR-DEF-07.CR-3
target: SCR-DEF-07
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 2c4882803853
to: 77cdbe671b03
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,3 +11,3 @@
       Spacer()
-      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .topTrailing).ref("F-DEL-2.AC2")
+      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .top).ref("F-DEL-2.AC2")
     }
```
