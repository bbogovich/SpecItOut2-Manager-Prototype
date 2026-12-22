---
id: DLG-GATE-01.CR-3
target: DLG-GATE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: picker labels shown once"
pins: [definition@0.2.0]
from: bcd14f666729
to: ba7124bf6193
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -20,3 +20,3 @@
   }.id("E3").callout(3, alignment: .topTrailing)
-  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner"); Text("Reviewer") }.id("E4").callout(4, alignment: .topTrailing) }
+  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner"); Text("Reviewer") }.labelsHidden().id("E4").callout(4, alignment: .topTrailing) }
   HStack(spacing: 6) { Text("Then:").font(.caption); Pill(text: "1 Define", tint: "#7048e8"); Pill(text: "2 Change request F-9.CR-1", tint: "#868e96"); Button("Stop here") }.id("E5").callout(5, alignment: .topTrailing)
```
