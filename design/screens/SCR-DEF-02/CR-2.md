---
id: SCR-DEF-02.CR-2
target: SCR-DEF-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 920ff84a4260
to: ded7b28a96af
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,5 +15,5 @@
       Button("Change request…")
-      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1).ref("F-DEF-2.AC1")
+      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .topTrailing).ref("F-DEF-2.AC1")
     }
-    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft").id("E2").callout(2).ref("F-DEF-2.AC7")
+    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft").id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-2.AC7")
     HStack(alignment: .top, spacing: 12) {
@@ -25,3 +25,3 @@
         Text("UC-1  Set a call time for a department").font(.callout)
-      }.frame(maxWidth: .infinity, alignment: .topLeading).id("E3").callout(3)
+      }.frame(maxWidth: .infinity, alignment: .topLeading).id("E3").callout(3, alignment: .topTrailing)
       VStack(alignment: .leading, spacing: 6) {
@@ -34,3 +34,3 @@
         }.padding(8).border("#f08c00").cornerRadius(6)
-      }.frame(width: 300).id("E4").callout(4).ref("F-DEF-2.AC1")
+      }.frame(width: 300).id("E4").callout(4, alignment: .topTrailing).ref("F-DEF-2.AC1")
     }
@@ -40,3 +40,3 @@
       Text("definition-reviewer: AC5 overlaps F-12.AC3; confirm which wins.").font(.caption).foregroundStyle(.secondary)
-    }.id("E5").callout(5)
+    }.id("E5").callout(5, alignment: .topTrailing)
   }
@@ -52,3 +52,3 @@
   }
-  .padding(10).frame(width: 240).id("E6").callout(6)
+  .padding(10).frame(width: 240).id("E6").callout(6, alignment: .topTrailing)
 } terminal: {
```
