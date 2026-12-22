---
id: DLG-VIBE-02.CR-2
target: DLG-VIBE-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 15285ae65949
to: b1b787abf881
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
   }
-  .id("E1").callout(1)
+  .id("E1").callout(1, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 4) {
@@ -20,4 +20,4 @@
   }
-  .id("E2").callout(2)
-  Text("Freezing stops the run, tags main, docs and issues as proto-v0.9.0, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+  .id("E2").callout(2, alignment: .topTrailing)
+  Text("Freezing stops the run, tags main, docs and issues as proto-v0.9.0, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
   Form {
@@ -26,5 +26,5 @@
   }
-  .id("E4").callout(4)
+  .id("E4").callout(4, alignment: .topTrailing)
   Text("The prototype stays frozen and is never converted.").font(.caption)
-  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5").callout(5) }
+  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
 }
```
