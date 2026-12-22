---
id: SCR-SHELL-01.CR-2
target: SCR-SHELL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: element markers at the top trailing corner, clear of the element's text"
pins: [definition@0.2.0]
from: 811ad85473dc
to: 39e63059df77
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -10,3 +10,3 @@
     NavigationSplitView {
-      WorkspaceSidebar(selection: "Inbox", inbox: 3).id("E1").callout(1)
+      WorkspaceSidebar(selection: "Inbox", inbox: 3).id("E1").callout(1, alignment: .topTrailing)
     } detail: {
@@ -15,12 +15,12 @@
           Text("SpecItOut").font(.headline)
-          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2").callout(2)
+          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2").callout(2, alignment: .topTrailing)
           Spacer()
-          Picker("View", selection: "Define") { ForEach(["Define", "Specify", "Release", "Trace"]) { v in Text(v) } }.pickerStyle(.segmented).id("E3").callout(3)
+          Picker("View", selection: "Define") { ForEach(["Define", "Specify", "Release", "Trace"]) { v in Text(v) } }.pickerStyle(.segmented).id("E3").callout(3, alignment: .topTrailing)
           Spacer()
-          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4").callout(4)
-          ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5").callout(5)
+          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4").callout(4, alignment: .topTrailing)
+          ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5").callout(5, alignment: .topTrailing)
         }
         HStack(alignment: .top, spacing: 0) {
-          VStack(alignment: .leading, spacing: 0) { content }.frame(maxWidth: .infinity, maxHeight: .infinity).id("E6").callout(6)
-          inspector.id("E7").callout(7)
+          VStack(alignment: .leading, spacing: 0) { content }.frame(maxWidth: .infinity, maxHeight: .infinity).id("E6").callout(6, alignment: .topTrailing)
+          inspector.id("E7").callout(7, alignment: .topTrailing)
         }
@@ -28,3 +28,3 @@
         Divider()
-        VStack(alignment: .leading, spacing: 0) { terminal }.frame(height: 170).id("E8").callout(8)
+        VStack(alignment: .leading, spacing: 0) { terminal }.frame(height: 170).id("E8").callout(8, alignment: .topTrailing)
       }
```
