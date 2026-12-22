---
id: SCR-DEF-07.CR-4
target: SCR-DEF-07
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: picker label shown once"
pins: [definition@0.2.0]
from: 77cdbe671b03
to: e37327c14187
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -35,3 +35,3 @@
       Text("Severity at or above").font(.caption)
-      Picker("Severity", selection: "high") { Text("critical"); Text("high"); Text("medium") }.pickerStyle(.menu)
+      Picker("Severity", selection: "high") { Text("critical"); Text("high"); Text("medium") }.labelsHidden().pickerStyle(.menu)
       Spacer()
```
