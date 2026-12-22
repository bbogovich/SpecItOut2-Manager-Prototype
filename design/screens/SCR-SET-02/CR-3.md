---
id: SCR-SET-02.CR-3
target: SCR-SET-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: c29ba2d9645c
to: ff30206f2945
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -29,5 +29,5 @@
     }
-    .id("E1").callout(1)
+    .id("E1").callout(1, alignment: .topTrailing)
     .ref("F-SET-2.AC1")
-    HStack { Button("New workspace…", systemImage: "plus").id("E3").callout(3); Spacer(); Button("Close") }
+    HStack { Button("New workspace…", systemImage: "plus").id("E3").callout(3, alignment: .topTrailing); Spacer(); Button("Close") }
   }
@@ -40,3 +40,3 @@
       Spacer()
-      Button("Add projects…", systemImage: "folder.badge.plus").id("E4").callout(4)
+      Button("Add projects…", systemImage: "folder.badge.plus").id("E4").callout(4, alignment: .topTrailing)
       Button("Initialize…", systemImage: "wand.and.stars")
@@ -50,3 +50,3 @@
     }
-    .id("E2").callout(2)
+    .id("E2").callout(2, alignment: .topTrailing)
     .ref("F-SET-2.AC4")
@@ -56,3 +56,3 @@
       Button("Project settings…")
-      Button("Remove from workspace").id("E5").callout(5)
+      Button("Remove from workspace").id("E5").callout(5, alignment: .topTrailing)
     }
```
