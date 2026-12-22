---
id: DLG-SET-03.CR-1
target: DLG-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: e1619c9f9273
to: 78d6c310ca62
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,8 +9,8 @@
   }
-  .id("E1")
+  .id("E1").callout(1)
   Text("Change to .claude/settings.json").font(.headline)
-  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }").id("E2").ref("F-SET-2.AC5")
-  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary).id("E3")
-  Checkbox("I agree to this change", isOn: true).id("E4")
-  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5") }
+  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }").id("E2").callout(2).ref("F-SET-2.AC5")
+  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
+  Checkbox("I agree to this change", isOn: true).id("E4").callout(4)
+  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5) }
 }
```
