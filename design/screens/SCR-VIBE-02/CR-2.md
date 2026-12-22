---
id: SCR-VIBE-02.CR-2
target: SCR-VIBE-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: a07800b620ff
to: ea272b5a2f67
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -12,3 +12,3 @@
     }
-    .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1)
+    .padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
     VStack(alignment: .leading, spacing: 6) {
@@ -19,4 +19,4 @@
     }
-    .padding(8).id("E2").callout(2)
-    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+    .padding(8).id("E2").callout(2, alignment: .topTrailing)
+    Text("No code was changed. Code changes only when an issue runs.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
     Spacer()
@@ -32,3 +32,3 @@
   }
-  .padding(10).frame(width: 260).id("E4").callout(4)
+  .padding(10).frame(width: 260).id("E4").callout(4, alignment: .topTrailing)
 } terminal: {
```
