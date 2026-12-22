---
id: SCR-SPEC-02.CR-2
target: SCR-SPEC-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 3a7f094e90aa
to: 63ed30da8b17
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
       Row("F-9 · Shoot day calendar", subtitle: "2 requirements · drafting · spec-author working", detail: "drafting")
-    }.id("E1").callout(1).ref("F-SPEC-1.AC1")
+    }.id("E1").callout(1, alignment: .topTrailing).ref("F-SPEC-1.AC1")
     Text("Other incoming issues").font(.headline)
@@ -17,3 +17,3 @@
       Row("#61 test case · edge test found a gap in R-CAL-002", subtitle: "from CallSheet-macOS", detail: "triage")
-    }.id("E2").callout(2)
+    }.id("E2").callout(2, alignment: .topTrailing)
   }
@@ -28,3 +28,3 @@
     Text("R-CAL-011 call time copy (new)").font(.caption)
-    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3").callout(3)
+    Button("Take into drafting").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing)
   }
```
