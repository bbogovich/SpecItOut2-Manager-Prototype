---
id: DLG-SHELL-01.CR-2
target: DLG-SHELL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: cd45fe4d9413
to: 5e355bcfbf44
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 8) {
-  HStack { SearchField("Open or search…").id("E1").callout(1); Button("All projects", systemImage: "chevron.up.down").id("E2").callout(2) }
+  HStack { SearchField("Open or search…").id("E1").callout(1, alignment: .topTrailing); Button("All projects", systemImage: "chevron.up.down").id("E2").callout(2, alignment: .topTrailing) }
   HStack(alignment: .top, spacing: 0) {
@@ -17,3 +17,3 @@
       }
-    }.frame(width: 380).id("E3").callout(3)
+    }.frame(width: 380).id("E3").callout(3, alignment: .topTrailing)
     Divider()
@@ -23,3 +23,3 @@
       Pill(text: "applied", tint: "#2f9e44")
-    }.padding(10).frame(width: 240).id("E4").callout(4)
+    }.padding(10).frame(width: 240).id("E4").callout(4, alignment: .topTrailing)
   }
```
