---
id: DLG-VIBE-02.CR-1
target: DLG-VIBE-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: a4a2711fac06
to: 15285ae65949
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -14,3 +14,3 @@
   }
-  .id("E1")
+  .id("E1").callout(1)
   VStack(alignment: .leading, spacing: 4) {
@@ -20,4 +20,4 @@
   }
-  .id("E2")
-  Text("Freezing stops the run, tags main, docs and issues as proto-v0.9.0, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).id("E3")
+  .id("E2").callout(2)
+  Text("Freezing stops the run, tags main, docs and issues as proto-v0.9.0, and makes the prototype read-only.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
   Form {
@@ -26,5 +26,5 @@
   }
-  .id("E4")
+  .id("E4").callout(4)
   Text("The prototype stays frozen and is never converted.").font(.caption)
-  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5") }
+  HStack { Button("Cancel"); Spacer(); Button("Back"); Button("Graduate…").buttonStyle(.borderedProminent).id("E5").callout(5) }
 }
```
