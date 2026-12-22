---
id: SCR-DOC-03.CR-2
target: SCR-DOC-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 4f5ede0161a2
to: 3fb7cd885658
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -7,3 +7,3 @@
     HStack { Text("Draft for 2 annotations · round 1").font(.title3); Pill(text: "drafted", tint: "#1c7ed6"); Spacer(); Text("call-times.md").font(.callout).monospaced() }
-    Text("Summary: adds a 30-minute grace window; changes one paragraph and adds one.").font(.callout).foregroundStyle(.secondary).id("E1").callout(1)
+    Text("Summary: adds a 30-minute grace window; changes one paragraph and adds one.").font(.callout).foregroundStyle(.secondary).id("E1").callout(1, alignment: .topTrailing)
     HStack(alignment: .top, spacing: 12) {
@@ -23,5 +23,5 @@
     }
-    .padding(8).border(.separator).id("E2").callout(2)
-    HStack { Button("Discard").foregroundStyle("#e03131"); Button("Revise…"); Spacer(); Button("Accept — file as issue").buttonStyle(.borderedProminent) }.id("E3").callout(3)
-    Text("Accept files a change request with this diff. No page is edited.").font(.caption).foregroundStyle(.secondary).id("E4").callout(4)
+    .padding(8).border(.separator).id("E2").callout(2, alignment: .topTrailing)
+    HStack { Button("Discard").foregroundStyle("#e03131"); Button("Revise…"); Spacer(); Button("Accept — file as issue").buttonStyle(.borderedProminent) }.id("E3").callout(3, alignment: .topTrailing)
+    Text("Accept files a change request with this diff. No page is edited.").font(.caption).foregroundStyle(.secondary).id("E4").callout(4, alignment: .topTrailing)
   }
```
