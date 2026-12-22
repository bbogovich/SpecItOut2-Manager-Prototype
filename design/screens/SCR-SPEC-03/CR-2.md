---
id: SCR-SPEC-03.CR-2
target: SCR-SPEC-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 810f8829c22c
to: c3ddf0fcecf1
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,3 +11,3 @@
       Spacer()
-      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").callout(1).ref("F-SPEC-4.AC1")
+      Button("Approve change set…").buttonStyle(.borderedProminent).id("E1").callout(1, alignment: .topTrailing).ref("F-SPEC-4.AC1")
     }
@@ -19,3 +19,3 @@
         Row("R-CAL-011 new", subtitle: "check: C3 names no condition", detail: "failing")
-      }.frame(width: 300).id("E2").callout(2)
+      }.frame(width: 300).id("E2").callout(2, alignment: .topTrailing)
       VStack(alignment: .leading, spacing: 6) {
@@ -26,5 +26,5 @@
         Text("+ TC-CAL-011: A department with no call time inherits the day's default.").font(.caption).foregroundStyle("#2f9e44")
-      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3).ref("F-SPEC-2.AC1")
+      }.frame(maxWidth: .infinity, alignment: .topLeading).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing).ref("F-SPEC-2.AC1")
     }
-    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131").id("E4").callout(4)
+    Text("R-CAL-011 fails the check; it is left out of the decision until it is ready.").font(.caption).foregroundStyle("#e03131").id("E4").callout(4, alignment: .topTrailing)
   }
@@ -39,3 +39,3 @@
   }
-  .padding(10).frame(width: 250).id("E5").callout(5)
+  .padding(10).frame(width: 250).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
