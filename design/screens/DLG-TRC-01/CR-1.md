---
id: DLG-TRC-01.CR-1
target: DLG-TRC-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: c4c70903297e
to: 79c89834b08e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,6 +6,6 @@
   Text("Confirm that UC-DEF-05 still holds").font(.title3).bold()
-  HStack { IDChip(id: "UC-DEF-05"); Text("cites"); IDChip(id: "F-12.AC2"); Text("changed in definition 0.4.0").font(.caption).foregroundStyle(.secondary) }.id("E1")
-  VStack(alignment: .leading, spacing: 2) { Text("Why nothing needs to change"); TextEditor(text: "The use case does not state the notification time; the AC change is within its wording.").frame(height: 70) }.id("E2")
-  Text("This repins UC-DEF-05 to definition 0.4.0 and posts the reason on issue #44, as Product Owner (ana).").font(.caption).foregroundStyle(.secondary).id("E3")
-  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).id("E4") }
+  HStack { IDChip(id: "UC-DEF-05"); Text("cites"); IDChip(id: "F-12.AC2"); Text("changed in definition 0.4.0").font(.caption).foregroundStyle(.secondary) }.id("E1").callout(1)
+  VStack(alignment: .leading, spacing: 2) { Text("Why nothing needs to change"); TextEditor(text: "The use case does not state the notification time; the AC change is within its wording.").frame(height: 70) }.id("E2").callout(2)
+  Text("This repins UC-DEF-05 to definition 0.4.0 and posts the reason on issue #44, as Product Owner (ana).").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+  HStack { Spacer(); Button("Cancel"); Button("Confirm").buttonStyle(.borderedProminent).id("E4").callout(4) }
 }
```
