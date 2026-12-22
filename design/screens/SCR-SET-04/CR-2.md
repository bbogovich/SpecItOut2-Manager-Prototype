---
id: SCR-SET-04.CR-2
target: SCR-SET-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 16fe60f0d887
to: e290242fe64a
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -28,3 +28,3 @@
   }
-  .id("E1").callout(1).ref("F-SET-4.AC1")
+  .id("E1").callout(1, alignment: .topTrailing).ref("F-SET-4.AC1")
   Text("Handles are aliases. Real names and emails stay in the organization's private data.").font(.caption).foregroundStyle(.secondary)
@@ -34,9 +34,9 @@
   }
-  .id("E2").callout(2).ref("F-INIT-2.AC3")
-  Text("Moving to 1.3.0 changes 4 items; 6 of this project's items would become suspect.").font(.caption).id("E3").callout(3).ref("F-INIT-2.AC4")
+  .id("E2").callout(2, alignment: .topTrailing).ref("F-INIT-2.AC3")
+  Text("Moving to 1.3.0 changes 4 items; 6 of this project's items would become suspect.").font(.caption).id("E3").callout(3, alignment: .topTrailing).ref("F-INIT-2.AC4")
   Text("Documentation site").font(.headline)
-  HStack { Picker("Audience", selection: "internal") { Text("internal") }; Text("public is refused: the repository is private").font(.caption).foregroundStyle(.secondary) }.id("E4").callout(4)
+  HStack { Picker("Audience", selection: "internal") { Text("internal") }; Text("public is refused: the repository is private").font(.caption).foregroundStyle(.secondary) }.id("E4").callout(4, alignment: .topTrailing)
   Text("Change to .specitout/sdd.json").font(.headline)
-  CodeBlock("  \"roles\": {\n    \"developer\": [\"ana\", \"ben\"],\n+   \"qa\": [\"dee\"]\n  }").id("E5").callout(5).ref("F-SET-4.AC3")
-  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).id("E6").callout(6) }
+  CodeBlock("  \"roles\": {\n    \"developer\": [\"ana\", \"ben\"],\n+   \"qa\": [\"dee\"]\n  }").id("E5").callout(5, alignment: .topTrailing).ref("F-SET-4.AC3")
+  HStack { Spacer(); Button("Cancel"); Button("Save and commit").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .topTrailing) }
 }
```
