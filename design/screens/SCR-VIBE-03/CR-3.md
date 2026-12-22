---
id: SCR-VIBE-03.CR-3
target: SCR-VIBE-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 6423dcabc2b7
to: 4a4500b65500
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -18,3 +18,3 @@
       Text("C2: A drag handle on each row reorders shots inside a scene.").background("#fff3bf")
-      HStack { Button("Prompt about this", systemImage: "bubble.left").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing); Text("⌥⌘A").font(.caption).foregroundStyle(.secondary) }
+      HStack { Button("Prompt about this", systemImage: "bubble.left").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top); Text("⌥⌘A").font(.caption).foregroundStyle(.secondary) }
       Text("TC-12 Reordering keeps scene numbers unchanged.").font(.callout)
```
