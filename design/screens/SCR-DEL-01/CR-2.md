---
id: SCR-DEL-01.CR-2
target: SCR-DEL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 9864e1b390ad
to: c767b6b90da2
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,3 +10,3 @@
       Spacer()
-      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1).ref("F-DEL-1.AC3")
+      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .topTrailing).ref("F-DEL-1.AC3")
     }
@@ -18,3 +18,3 @@
       Row("TC-A5  A link shows the latest sheet", subtitle: "F-10.AC5", detail: "waived: ben")
-    }.id("E2").callout(2).ref("F-DEL-1.AC1")
+    }.id("E2").callout(2, alignment: .topTrailing).ref("F-DEL-1.AC1")
   }
@@ -28,4 +28,4 @@
     Text("Observed: the sheet still opens.").font(.caption).foregroundStyle("#e03131")
-    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3").callout(3)
-    Button("Open build and run").buttonStyle(.borderedProminent).id("E4").callout(4)
+    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3").callout(3, alignment: .topTrailing)
+    Button("Open build and run").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
   }
```
