---
id: DLG-SET-03.CR-2
target: DLG-SET-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 78d6c310ca62
to: 0bd3475dc05a
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -9,8 +9,8 @@
   }
-  .id("E1").callout(1)
+  .id("E1").callout(1, alignment: .topTrailing)
   Text("Change to .claude/settings.json").font(.headline)
-  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }").id("E2").callout(2).ref("F-SET-2.AC5")
-  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3)
-  Checkbox("I agree to this change", isOn: true).id("E4").callout(4)
-  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5) }
+  CodeBlock("  \"enabledPlugins\": {\n-   \"specitout@specitout-plugins\": true\n+   \"vibeitout@specitout-plugins\": true\n  }").id("E2").callout(2, alignment: .topTrailing).ref("F-SET-2.AC5")
+  Text("Takes effect in a new agent session. Sessions already running keep their plugin.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
+  Checkbox("I agree to this change", isOn: true).id("E4").callout(4, alignment: .topTrailing)
+  HStack { Spacer(); Button("Cancel"); Button("Apply").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .topTrailing) }
 }
```
