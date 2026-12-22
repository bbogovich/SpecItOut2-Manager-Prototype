---
id: DLG-SHELL-01.CR-1
target: DLG-SHELL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: b32f054b1bce
to: cd45fe4d9413
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 8) {
-  HStack { SearchField("Open or search…").id("E1"); Button("All projects", systemImage: "chevron.up.down").id("E2") }
+  HStack { SearchField("Open or search…").id("E1").callout(1); Button("All projects", systemImage: "chevron.up.down").id("E2").callout(2) }
   HStack(alignment: .top, spacing: 0) {
@@ -17,3 +17,3 @@
       }
-    }.frame(width: 380).id("E3")
+    }.frame(width: 380).id("E3").callout(3)
     Divider()
@@ -23,3 +23,3 @@
       Pill(text: "applied", tint: "#2f9e44")
-    }.padding(10).frame(width: 240).id("E4")
+    }.padding(10).frame(width: 240).id("E4").callout(4)
   }
```
