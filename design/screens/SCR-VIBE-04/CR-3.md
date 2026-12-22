---
id: SCR-VIBE-04.CR-3
target: SCR-VIBE-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 523704abeb74
to: 9d955b4baa53
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -24,3 +24,3 @@
     HStack(spacing: 8) {
-      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .topTrailing)
+      Button("Run audit", systemImage: "magnifyingglass").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top)
       Text("Files an audit issue, corrects documents, queues refactors.").font(.caption).foregroundStyle(.secondary)
```
