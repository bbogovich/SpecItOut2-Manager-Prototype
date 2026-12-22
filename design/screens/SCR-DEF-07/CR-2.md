---
id: SCR-DEF-07.CR-2
target: SCR-DEF-07
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: a9c92f84e383
to: 2c4882803853
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,3 +11,3 @@
       Spacer()
-      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1).ref("F-DEL-2.AC2")
+      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .topTrailing).ref("F-DEL-2.AC2")
     }
@@ -24,3 +24,3 @@
           Row("Fixes: #52, #55", subtitle: "closed since v1.2.0", detail: "clean")
-        }.id("E2").callout(2)
+        }.id("E2").callout(2, alignment: .topTrailing)
       }.frame(maxWidth: .infinity, alignment: .topLeading)
@@ -31,3 +31,3 @@
         Button("Edit notes")
-      }.frame(width: 300).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3)
+      }.frame(width: 300).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing)
     }
@@ -38,3 +38,3 @@
       Text("A recorded release cannot be changed; a mistake goes in the next release's notes.").font(.caption).foregroundStyle(.secondary)
-    }.id("E4").callout(4).ref("F-DEL-2.AC5")
+    }.id("E4").callout(4, alignment: .topTrailing).ref("F-DEL-2.AC5")
   }
@@ -48,3 +48,3 @@
   }
-  .padding(10).frame(width: 240).id("E5").callout(5)
+  .padding(10).frame(width: 240).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
