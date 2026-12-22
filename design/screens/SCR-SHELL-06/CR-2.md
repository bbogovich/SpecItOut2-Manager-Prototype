---
id: SCR-SHELL-06.CR-2
target: SCR-SHELL-06
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: b4d1138a887c
to: 67df8d9dce96
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -6,4 +6,4 @@
   VStack(alignment: .leading, spacing: 8) {
-    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("3 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }.id("E1").callout(1)
-    Text("Ran while you were away: 3 sessions, 11 checks passed, 2 decisions now wait").font(.caption).padding(6).border(.separator).cornerRadius(6).id("E4").callout(4)
+    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("3 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }.id("E1").callout(1, alignment: .topTrailing)
+    Text("Ran while you were away: 3 sessions, 11 checks passed, 2 decisions now wait").font(.caption).padding(6).border(.separator).cornerRadius(6).id("E4").callout(4, alignment: .topTrailing)
     List {
@@ -15,5 +15,5 @@
         Row("Answer · #57 Which time zone for call times?", subtitle: "needs-clarification · waiting 3 h", detail: "BuildItOut")
-      }.id("E3").callout(3)
+      }.id("E3").callout(3, alignment: .topTrailing)
     }
-    .id("E2").callout(2)
+    .id("E2").callout(2, alignment: .topTrailing)
     .ref("F-NAV-1.AC1")
@@ -27,5 +27,5 @@
     Button("Diff against 0.4.0  ⌘D")
-    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E6").callout(6)
+    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .topTrailing)
   }
-  .padding(10).frame(width: 300).id("E5").callout(5)
+  .padding(10).frame(width: 300).id("E5").callout(5, alignment: .topTrailing)
 } terminal: {
```
