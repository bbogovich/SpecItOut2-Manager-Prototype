---
id: DLG-CMN-02.CR-2
target: DLG-CMN-02
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: e21419a9aa86
to: 44b53673f6cc
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -11,7 +11,7 @@
     Text("   Yes; added AC4 for day players.").font(.callout)
-  }.id("E1").callout(1)
-  TextEditor(text: "Reply…").frame(height: 54).id("E2").callout(2)
+  }.id("E1").callout(1, alignment: .topTrailing)
+  TextEditor(text: "Reply…").frame(height: 54).id("E2").callout(2, alignment: .topTrailing)
   HStack {
-    SegmentedControl(items: ["Feedback to agent", "Comment"], selected: 1).id("E3").callout(3)
-    Spacer(); Button("Cancel"); Button("Send  ⌘↩").buttonStyle(.borderedProminent).id("E4").callout(4)
+    SegmentedControl(items: ["Feedback to agent", "Comment"], selected: 1).id("E3").callout(3, alignment: .topTrailing)
+    Spacer(); Button("Cancel"); Button("Send  ⌘↩").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing)
   }
```
