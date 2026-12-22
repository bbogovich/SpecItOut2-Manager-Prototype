---
id: DLG-DEF-02.CR-3
target: DLG-DEF-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: c303a359875f
to: 4b5e5242e12a
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -20,3 +20,3 @@
   Text("A revision must name what it supersedes.").font(.caption).foregroundStyle(.secondary)
-  HStack { Spacer(); Button("Cancel"); Button("File change request").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("File change request").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
 }
```
