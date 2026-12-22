---
id: SCR-DEF-02.CR-1
target: SCR-DEF-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 0008ccd168cc
to: 920ff84a4260
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Feature detail — SpecItOut", id: "SCR-DEF-02", device: .desktop, chrome: "none")
+@Screen(title: "Feature detail — SpecItOut", id: "SCR-DEF-02", device: .desktop, chrome: "macos")
 
@@ -15,5 +15,5 @@
       Button("Change request…")
-      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").ref("F-DEF-2.AC1")
+      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1).ref("F-DEF-2.AC1")
     }
-    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft").id("E2").ref("F-DEF-2.AC7")
+    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft").id("E2").callout(2).ref("F-DEF-2.AC7")
     HStack(alignment: .top, spacing: 12) {
@@ -25,3 +25,3 @@
         Text("UC-1  Set a call time for a department").font(.callout)
-      }.frame(maxWidth: .infinity, alignment: .topLeading).id("E3")
+      }.frame(maxWidth: .infinity, alignment: .topLeading).id("E3").callout(3)
       VStack(alignment: .leading, spacing: 6) {
@@ -34,3 +34,3 @@
         }.padding(8).border("#f08c00").cornerRadius(6)
-      }.frame(width: 300).id("E4").ref("F-DEF-2.AC1")
+      }.frame(width: 300).id("E4").callout(4).ref("F-DEF-2.AC1")
     }
@@ -40,3 +40,3 @@
       Text("definition-reviewer: AC5 overlaps F-12.AC3; confirm which wins.").font(.caption).foregroundStyle(.secondary)
-    }.id("E5")
+    }.id("E5").callout(5)
   }
@@ -52,3 +52,3 @@
   }
-  .padding(10).frame(width: 240).id("E6")
+  .padding(10).frame(width: 240).id("E6").callout(6)
 } terminal: {
```
