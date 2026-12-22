---
id: SCR-DEL-01.CR-3
target: SCR-DEL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: c767b6b90da2
to: 687efeba5619
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,3 +10,3 @@
       Spacer()
-      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .topTrailing).ref("F-DEL-1.AC3")
+      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .top).ref("F-DEL-1.AC3")
     }
@@ -29,3 +29,3 @@
     HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3").callout(3, alignment: .topTrailing)
-    Button("Open build and run").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
+    Button("Open build and run").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
   }
```
