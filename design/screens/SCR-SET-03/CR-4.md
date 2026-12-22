---
id: SCR-SET-03.CR-4
target: SCR-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: picker labels shown once"
pins: [definition@0.2.0]
from: 4a0c32a819ef
to: e04d113938f7
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -23,5 +23,5 @@
   List {
-    HStack { Text("implementer").frame(width: 160, alignment: .leading); Picker("Model", selection: "sonnet") { Text("sonnet") }; Spacer(); Toggle("Delegated", isOn: false) }
-    HStack { Text("issue-reviewer").frame(width: 160, alignment: .leading); Picker("Model", selection: "opus") { Text("opus") }; Spacer(); Toggle("Delegated", isOn: true) }
-    HStack { Text("vault-scribe").frame(width: 160, alignment: .leading); Picker("Model", selection: "haiku") { Text("haiku") }; Spacer(); Toggle("Delegated", isOn: true) }
+    HStack { Text("implementer").frame(width: 160, alignment: .leading); Picker("Model", selection: "sonnet") { Text("sonnet") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: false) }
+    HStack { Text("issue-reviewer").frame(width: 160, alignment: .leading); Picker("Model", selection: "opus") { Text("opus") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: true) }
+    HStack { Text("vault-scribe").frame(width: 160, alignment: .leading); Picker("Model", selection: "haiku") { Text("haiku") }.labelsHidden(); Spacer(); Toggle("Delegated", isOn: true) }
   }
```
