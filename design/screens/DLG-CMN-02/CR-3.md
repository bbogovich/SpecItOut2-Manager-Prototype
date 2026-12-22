---
id: DLG-CMN-02.CR-3
target: DLG-CMN-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 44b53673f6cc
to: 0a81b215c807
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
     SegmentedControl(items: ["Feedback to agent", "Comment"], selected: 1).id("E3").callout(3, alignment: .topTrailing)
-    Spacer(); Button("Cancel"); Button("Send  ⌘↩").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
+    Spacer(); Button("Cancel"); Button("Send  ⌘↩").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
   }
```
