---
id: DLG-CMN-04.CR-1
target: DLG-CMN-04
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: e8d2fc2630d1
to: 85261e330783
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 10) {
-  HStack { Icon("exclamationmark.triangle"); Text("Could not read the issues of CallSheet-macOS").font(.title3) }.id("E1")
+  HStack { Icon("exclamationmark.triangle"); Text("Could not read the issues of CallSheet-macOS").font(.title3) }.id("E1").callout(1)
   Text("The issue client exited with status 1: no forge token found.").font(.callout)
@@ -9,7 +9,7 @@
     Text("Command").font(.caption).foregroundStyle(.secondary)
-    CodeBlock(code: "sio issues list --project CallSheet-macOS --label ready").id("E2")
+    CodeBlock(code: "sio issues list --project CallSheet-macOS --label ready").id("E2").callout(2)
     Button("Copy command", systemImage: "doc.on.doc")
   }
-  DisclosureGroup("Show log") { Terminal(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3")
-  HStack { Button("Fix setup…").id("E4"); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5") }
+  DisclosureGroup("Show log") { Terminal(lines: ["error: forge token alias keychain:callsheet not found"]) }.id("E3").callout(3)
+  HStack { Button("Fix setup…").id("E4").callout(4); Spacer(); Button("Close"); Button("Retry").buttonStyle(.borderedProminent).id("E5").callout(5) }
 }
```
