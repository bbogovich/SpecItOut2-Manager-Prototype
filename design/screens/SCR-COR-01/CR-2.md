---
id: SCR-COR-01.CR-2
target: SCR-COR-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: c08b61dca8de
to: 67a5697fb9e3
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -16,3 +16,3 @@
       }
-    }.padding(10).frame(width: 300).id("E1").callout(1)
+    }.padding(10).frame(width: 300).id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 8) {
@@ -22,3 +22,3 @@
       HStack { Chip("reopen-camera-blank.png"); Chip("run-0412.log") }
-    }.padding(10).frame(maxWidth: .infinity).id("E2").callout(2)
+    }.padding(10).frame(maxWidth: .infinity).id("E2").callout(2, alignment: .topTrailing)
   }
@@ -31,3 +31,3 @@
       HStack { Button("Confirm").buttonStyle(.borderedProminent); Button("Reject…"); Button("Triage with agent") }
-    }.id("E3").callout(3)
+    }.id("E3").callout(3, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 4) {
@@ -35,4 +35,4 @@
       Text("None yet.").font(.caption).foregroundStyle(.secondary)
-    }.id("E4").callout(4)
-    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5").callout(5)
+    }.id("E4").callout(4, alignment: .topTrailing)
+    Button("Diagnose…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing)
   }.padding(10).frame(width: 300)
```
