---
id: SCR-SET-02.CR-2
target: SCR-SET-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: 2d38c27014b2
to: c29ba2d9645c
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Workspace manager", id: "SCR-SET-02", device: .fit, chrome: "none")
+@Screen(title: "Workspace manager", id: "SCR-SET-02", device: .fit, chrome: "macos")
 
@@ -29,5 +29,5 @@
     }
-    .id("E1")
+    .id("E1").callout(1)
     .ref("F-SET-2.AC1")
-    HStack { Button("New workspace…", systemImage: "plus").id("E3"); Spacer(); Button("Close") }
+    HStack { Button("New workspace…", systemImage: "plus").id("E3").callout(3); Spacer(); Button("Close") }
   }
@@ -40,3 +40,3 @@
       Spacer()
-      Button("Add projects…", systemImage: "folder.badge.plus").id("E4")
+      Button("Add projects…", systemImage: "folder.badge.plus").id("E4").callout(4)
       Button("Initialize…", systemImage: "wand.and.stars")
@@ -50,3 +50,3 @@
     }
-    .id("E2")
+    .id("E2").callout(2)
     .ref("F-SET-2.AC4")
@@ -56,3 +56,3 @@
       Button("Project settings…")
-      Button("Remove from workspace").id("E5")
+      Button("Remove from workspace").id("E5").callout(5)
     }
```
