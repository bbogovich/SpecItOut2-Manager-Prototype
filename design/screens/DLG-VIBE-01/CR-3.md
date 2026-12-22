---
id: DLG-VIBE-01.CR-3
target: DLG-VIBE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 6ed5c352b25a
to: bf814be6ff0e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
   Text("Waiting behind it: #45 Crew call list").font(.caption).foregroundStyle(.secondary)
-  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
+  HStack { Button("Open R-SHOT-009"); Spacer(); Button("Cancel"); Button("Answer and re-queue").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
 }
```
