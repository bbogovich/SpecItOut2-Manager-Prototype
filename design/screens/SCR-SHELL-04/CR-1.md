---
id: SCR-SHELL-04.CR-1
target: SCR-SHELL-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: bf6faac34587
to: 0d2ca419ccec
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,3 +6,3 @@
   HStack { IDChip(id: "F-12"); Text("Call times per department").font(.headline) }
-  HStack(spacing: 6) { Pill(text: "ready", tint: "#f08c00"); Pill(text: "1 suspect", tint: "#e8590c") }.id("E1")
+  HStack(spacing: 6) { Pill(text: "ready", tint: "#f08c00"); Pill(text: "1 suspect", tint: "#e8590c") }.id("E1").callout(1)
   Divider()
@@ -13,3 +13,3 @@
     Text("AC3 has no covering test").font(.caption).foregroundStyle("#e8590c")
-  }.id("E2")
+  }.id("E2").callout(2)
   Divider()
@@ -19,3 +19,3 @@
     Text("Resubmitted by agent definition-author · 4 days ago").font(.caption)
-  }.id("E3")
+  }.id("E3").callout(3)
   Divider()
@@ -25,4 +25,4 @@
     Button("Diff against 0.4.0  ⌘D", systemImage: "plus.forwardslash.minus")
-  }.id("E4")
-  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5")
+  }.id("E4").callout(4)
+  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5").callout(5)
 }
```
