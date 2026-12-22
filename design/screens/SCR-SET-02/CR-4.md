---
id: SCR-SET-02.CR-4
target: SCR-SET-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: ff30206f2945
to: 0a811b3f6564
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -31,3 +31,3 @@
     .ref("F-SET-2.AC1")
-    HStack { Button("New workspace…", systemImage: "plus").id("E3").callout(3, alignment: .topTrailing); Spacer(); Button("Close") }
+    HStack { Button("New workspace…", systemImage: "plus").id("E3").callout(3, alignment: .top); Spacer(); Button("Close") }
   }
@@ -40,3 +40,3 @@
       Spacer()
-      Button("Add projects…", systemImage: "folder.badge.plus").id("E4").callout(4, alignment: .topTrailing)
+      Button("Add projects…", systemImage: "folder.badge.plus").id("E4").callout(4, alignment: .top)
       Button("Initialize…", systemImage: "wand.and.stars")
@@ -56,3 +56,3 @@
       Button("Project settings…")
-      Button("Remove from workspace").id("E5").callout(5, alignment: .topTrailing)
+      Button("Remove from workspace").id("E5").callout(5, alignment: .top)
     }
```
