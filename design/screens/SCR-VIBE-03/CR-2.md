---
id: SCR-VIBE-03.CR-2
target: SCR-VIBE-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: d2b8fbf69f9a
to: 6423dcabc2b7
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,3 +9,3 @@
       Spacer()
-      Pill(text: "7 changed since 09:40", tint: "#e8590c").id("E2").callout(2)
+      Pill(text: "7 changed since 09:40", tint: "#e8590c").id("E2").callout(2, alignment: .topTrailing)
       Button("Compare versions…", systemImage: "arrow.triangle.2.circlepath")
@@ -18,6 +18,6 @@
       Text("C2: A drag handle on each row reorders shots inside a scene.").background("#fff3bf")
-      HStack { Button("Prompt about this", systemImage: "bubble.left").buttonStyle(.borderedProminent).id("E3").callout(3); Text("⌥⌘A").font(.caption).foregroundStyle(.secondary) }
+      HStack { Button("Prompt about this", systemImage: "bubble.left").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing); Text("⌥⌘A").font(.caption).foregroundStyle(.secondary) }
       Text("TC-12 Reordering keeps scene numbers unchanged.").font(.callout)
     }
-    .padding(12).border(.separator).cornerRadius(6).id("E1").callout(1)
+    .padding(12).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
     Spacer()
@@ -32,3 +32,3 @@
   }
-  .padding(10).frame(width: 260).id("E4").callout(4)
+  .padding(10).frame(width: 260).id("E4").callout(4, alignment: .topTrailing)
 } terminal: {
```
