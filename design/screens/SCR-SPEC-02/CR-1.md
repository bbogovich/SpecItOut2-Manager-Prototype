---
id: SCR-SPEC-02.CR-1
target: SCR-SPEC-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 0184f0934fa0
to: 3a7f094e90aa
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Incoming batches — SpecItOut", id: "SCR-SPEC-02", device: .desktop, chrome: "none")
+@Screen(title: "Incoming batches — SpecItOut", id: "SCR-SPEC-02", device: .desktop, chrome: "macos")
 
@@ -12,3 +12,3 @@
       Row("F-9 · Shoot day calendar", subtitle: "2 requirements · drafting · spec-author working", detail: "drafting")
-    }.id("E1").ref("F-SPEC-1.AC1")
+    }.id("E1").callout(1).ref("F-SPEC-1.AC1")
     Text("Other incoming issues").font(.headline)
@@ -17,3 +17,3 @@
       Row("#61 test case · edge test found a gap in R-CAL-002", subtitle: "from CallSheet-macOS", detail: "triage")
-    }.id("E2")
+    }.id("E2").callout(2)
   }
@@ -28,3 +28,3 @@
     Text("R-CAL-011 call time copy (new)").font(.caption)
-    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3")
+    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3").callout(3)
   }
```
