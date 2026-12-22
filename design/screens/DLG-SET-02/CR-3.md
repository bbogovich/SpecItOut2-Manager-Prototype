---
id: DLG-SET-02.CR-3
target: DLG-SET-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 893718ed98ce
to: 28cb1417998e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -39,5 +39,5 @@
     Text("1 project needs its plugin fixed.").font(.caption).foregroundStyle("#e03131")
-    Button("Fix…").id("E3").callout(3, alignment: .topTrailing)
+    Button("Fix…").id("E3").callout(3, alignment: .top)
     Spacer()
-    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
+    Button("Cancel"); Button("Add 5 projects").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
   }
```
