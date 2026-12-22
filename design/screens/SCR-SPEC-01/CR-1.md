---
id: SCR-SPEC-01.CR-1
target: SCR-SPEC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 3c878ae9f51d
to: 05197ab397c0
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Specification document — SpecItOut", id: "SCR-SPEC-01", device: .desktop, chrome: "none")
+@Screen(title: "Specification document — SpecItOut", id: "SCR-SPEC-01", device: .desktop, chrome: "macos")
 
@@ -11,3 +11,3 @@
       Button("Annotations", systemImage: "bubble.left")
-    }.id("E1")
+    }.id("E1").callout(1)
     VStack(alignment: .leading, spacing: 8) {
@@ -15,3 +15,3 @@
       Text("The calendar stores one call time for each department on a shoot day.").font(.callout)
-      Text("A call time is a time of day in the shoot's time zone; it applies to every crew member of the department, including night shoots.").font(.callout).background("#fff3bf").id("E2").ref("F-SPEC-3.AC1")
+      Text("A call time is a time of day in the shoot's time zone; it applies to every crew member of the department, including night shoots.").font(.callout).background("#fff3bf").id("E2").callout(2).ref("F-SPEC-3.AC1")
       Text("TC-CAL-011  A department with no call time inherits the day's default.").font(.caption).foregroundStyle(.secondary)
@@ -35,3 +35,3 @@
   }
-  .padding(10).frame(width: 280).id("E3")
+  .padding(10).frame(width: 280).id("E3").callout(3)
 } terminal: {
```
