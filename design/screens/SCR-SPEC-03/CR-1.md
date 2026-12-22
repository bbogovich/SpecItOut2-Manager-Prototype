---
id: SCR-SPEC-03.CR-1
target: SCR-SPEC-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 4b8f4fccb408
to: 810f8829c22c
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Change set review — SpecItOut", id: "SCR-SPEC-03", device: .desktop, chrome: "none")
+@Screen(title: "Change set review — SpecItOut", id: "SCR-SPEC-03", device: .desktop, chrome: "macos")
 
@@ -11,3 +11,3 @@
       Spacer()
-      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").ref("F-SPEC-4.AC1")
+      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").callout(1).ref("F-SPEC-4.AC1")
     }
@@ -19,3 +19,3 @@
         Row("R-CAL-011 new", subtitle: "check: C3 names no condition", detail: "failing")
-      }.frame(width: 300).id("E2")
+      }.frame(width: 300).id("E2").callout(2)
       VStack(alignment: .leading, spacing: 6) {
@@ -26,5 +26,5 @@
         Text("+ TC-CAL-011: A department with no call time inherits the day's default.").font(.caption).foregroundStyle("#2f9e44")
-      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).id("E3").ref("F-SPEC-2.AC1")
+      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3).ref("F-SPEC-2.AC1")
     }
-    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131").id("E4")
+    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131").id("E4").callout(4)
   }
@@ -39,3 +39,3 @@
   }
-  .padding(10).frame(width: 250).id("E5")
+  .padding(10).frame(width: 250).id("E5").callout(5)
 } terminal: {
```
