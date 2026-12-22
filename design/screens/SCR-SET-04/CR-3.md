---
id: SCR-SET-04.CR-3
target: SCR-SET-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: e290242fe64a
to: 9626d8a41745
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -40,3 +40,3 @@
   CodeBlock("  \"roles\": {\n    \"developer\": [\"ana\", \"ben\"],\n+   \"qa\": [\"dee\"]\n  }").id("E5").callout(5, alignment: .topTrailing).ref("F-SET-4.AC3")
-  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .topTrailing) }
+  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .top) }
 }
```
