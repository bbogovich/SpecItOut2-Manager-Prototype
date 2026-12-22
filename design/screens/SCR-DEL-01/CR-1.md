---
id: SCR-DEL-01.CR-1
target: SCR-DEL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 340dad415697
to: 9864e1b390ad
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Acceptance items — SpecItOut", id: "SCR-DEL-01", device: .desktop, chrome: "none")
+@Screen(title: "Acceptance items — SpecItOut", id: "SCR-DEL-01", device: .desktop, chrome: "macos")
 
@@ -10,3 +10,3 @@
       Spacer()
-      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").ref("F-DEL-1.AC3")
+      Button("Accept work item…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1).ref("F-DEL-1.AC3")
     }
@@ -18,3 +18,3 @@
       Row("TC-A5  A link shows the latest sheet", subtitle: "F-10.AC5", detail: "waived: ben")
-    }.id("E2").ref("F-DEL-1.AC1")
+    }.id("E2").callout(2).ref("F-DEL-1.AC1")
   }
@@ -28,4 +28,4 @@
     Text("Observed: the sheet still opens.").font(.caption).foregroundStyle("#e03131")
-    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3")
-    Button("Open build and run").buttonStyle(.borderedProminent).id("E4")
+    HStack { Button("Pass"); Button("Fail"); Button("Waive…") }.id("E3").callout(3)
+    Button("Open build and run").buttonStyle(.borderedProminent).id("E4").callout(4)
   }
```
