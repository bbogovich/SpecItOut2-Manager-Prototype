---
id: DLG-GATE-01.CR-2
target: DLG-GATE-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 1214e6b9a3fa
to: bcd14f666729
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,3 +5,3 @@
 VStack(alignment: .leading, spacing: 10) {
-  HStack { Text("Define gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("Step 1 of 2").font(.caption).foregroundStyle(.secondary) }.id("E1").callout(1)
+  HStack { Text("Define gate").font(.title3); IDChip(id: "F-12"); Text("Call times per department").font(.headline); Spacer(); Text("Step 1 of 2").font(.caption).foregroundStyle(.secondary) }.id("E1").callout(1, alignment: .topTrailing)
   Text("Written by agent definition-author · reviewed by definition-reviewer").font(.caption).foregroundStyle(.secondary)
@@ -13,3 +13,3 @@
     Button("Open diff  ⌘D", systemImage: "plus.forwardslash.minus")
-  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2)
+  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
   VStack(alignment: .leading, spacing: 3) {
@@ -19,7 +19,7 @@
     Text("· move the definition from 0.4.0 to 0.5.0 when released").font(.caption)
-  }.id("E3").callout(3)
-  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner"); Text("Reviewer") }.id("E4").callout(4) }
-  HStack(spacing: 6) { Text("Then:").font(.caption); Pill(text: "1 Define", tint: "#7048e8"); Pill(text: "2 Change request F-9.CR-1", tint: "#868e96"); Button("Stop here") }.id("E5").callout(5)
-  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 48).id("E6").callout(6)
-  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent) }.id("E7").callout(7).ref("F-GEN-1.AC1")
+  }.id("E3").callout(3, alignment: .topTrailing)
+  HStack { Text("Acting as").font(.caption); Picker("Role", selection: "Product Owner") { Text("Product Owner"); Text("Reviewer") }.id("E4").callout(4, alignment: .topTrailing) }
+  HStack(spacing: 6) { Text("Then:").font(.caption); Pill(text: "1 Define", tint: "#7048e8"); Pill(text: "2 Change request F-9.CR-1", tint: "#868e96"); Button("Stop here") }.id("E5").callout(5, alignment: .topTrailing)
+  TextEditor(text: "Comment (required to request changes or reject)").frame(height: 48).id("E6").callout(6, alignment: .topTrailing)
+  HStack { Button("Reject  ⌘⌫").foregroundStyle("#e03131"); Button("Request changes  ⌥⌘↩"); Spacer(); Button("Cancel"); Button("Approve  ⌘↩").buttonStyle(.borderedProminent) }.id("E7").callout(7, alignment: .topTrailing).ref("F-GEN-1.AC1")
 }
```
