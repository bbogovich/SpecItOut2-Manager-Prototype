---
id: DLG-DEF-03.CR-2
target: DLG-DEF-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 1a8d07bd82bd
to: 3e0c44b4ee0e
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,4 +6,4 @@
   HStack { Text("Withdraw work item").font(.title3); Spacer(); IDChip(id: "F-13") }
-  SegmentedControl(items: ["Put on hold", "Withdraw"], selected: "Withdraw").id("E1").callout(1)
-  TextEditor(text: "Weather is now out of scope for the first release.").frame(height: 60).id("E2").callout(2)
+  SegmentedControl(items: ["Put on hold", "Withdraw"], selected: "Withdraw").id("E1").callout(1, alignment: .topTrailing)
+  TextEditor(text: "Weather is now out of scope for the first release.").frame(height: 60).id("E2").callout(2, alignment: .topTrailing)
   Text("Withdrawing will").font(.headline)
@@ -13,4 +13,4 @@
     Text("Report merged code to the developer: CallSheet-macOS 3e9a1c2").font(.caption).foregroundStyle("#e03131")
-  }.padding(8).border(.separator).cornerRadius(6).id("E3").callout(3).ref("F-DEF-4.AC3")
-  HStack { Spacer(); Button("Cancel"); Button("Withdraw…").buttonStyle(.borderedProminent).id("E4").callout(4) }
+  }.padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing).ref("F-DEF-4.AC3")
+  HStack { Spacer(); Button("Cancel"); Button("Withdraw…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .topTrailing) }
 }
```
