---
id: SCR-SHELL-04.CR-2
target: SCR-SHELL-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 0d2ca419ccec
to: de9e114f9650
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,3 +6,3 @@
   HStack { IDChip(id: "F-12"); Text("Call times per department").font(.headline) }
-  HStack(spacing: 6) { Pill(text: "ready", tint: "#f08c00"); Pill(text: "1 suspect", tint: "#e8590c") }.id("E1").callout(1)
+  HStack(spacing: 6) { Pill(text: "ready", tint: "#f08c00"); Pill(text: "1 suspect", tint: "#e8590c") }.id("E1").callout(1, alignment: .topTrailing)
   Divider()
@@ -13,3 +13,3 @@
     Text("AC3 has no covering test").font(.caption).foregroundStyle("#e8590c")
-  }.id("E2").callout(2)
+  }.id("E2").callout(2, alignment: .topTrailing)
   Divider()
@@ -19,3 +19,3 @@
     Text("Resubmitted by agent definition-author · 4 days ago").font(.caption)
-  }.id("E3").callout(3)
+  }.id("E3").callout(3, alignment: .topTrailing)
   Divider()
@@ -25,4 +25,4 @@
     Button("Diff against 0.4.0  ⌘D", systemImage: "plus.forwardslash.minus")
-  }.id("E4").callout(4)
-  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5").callout(5)
+  }.id("E4").callout(4, alignment: .topTrailing)
+  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing)
 }
```
