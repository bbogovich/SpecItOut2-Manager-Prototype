---
id: SCR-SHELL-01.CR-1
target: SCR-SHELL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: ae797d4fb33d
to: 811ad85473dc
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -2,3 +2,3 @@
 import "sio/shell"
-@Screen(title: "Main window — SpecItOut", id: "SCR-SHELL-01", device: .desktop, chrome: "none")
+@Screen(title: "Main window — SpecItOut", id: "SCR-SHELL-01", device: .desktop, chrome: "macos")
 
@@ -10,3 +10,3 @@
     NavigationSplitView {
-      WorkspaceSidebar(selection: "Inbox", inbox: 3).id("E1")
+      WorkspaceSidebar(selection: "Inbox", inbox: 3).id("E1").callout(1)
     } detail: {
@@ -15,12 +15,12 @@
           Text("SpecItOut").font(.headline)
-          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2")
+          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2").callout(2)
           Spacer()
-          Picker("View", selection: "Define") { ForEach(["Define", "Specify", "Release", "Trace"]) { v in Text(v) } }.pickerStyle(.segmented).id("E3")
+          Picker("View", selection: "Define") { ForEach(["Define", "Specify", "Release", "Trace"]) { v in Text(v) } }.pickerStyle(.segmented).id("E3").callout(3)
           Spacer()
-          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4")
-          ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5")
+          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4").callout(4)
+          ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5").callout(5)
         }
         HStack(alignment: .top, spacing: 0) {
-          VStack(alignment: .leading, spacing: 0) { content }.frame(maxWidth: .infinity, maxHeight: .infinity).id("E6")
-          inspector.id("E7")
+          VStack(alignment: .leading, spacing: 0) { content }.frame(maxWidth: .infinity, maxHeight: .infinity).id("E6").callout(6)
+          inspector.id("E7").callout(7)
         }
@@ -28,3 +28,3 @@
         Divider()
-        VStack(alignment: .leading, spacing: 0) { terminal }.frame(height: 170).id("E8")
+        VStack(alignment: .leading, spacing: 0) { terminal }.frame(height: 170).id("E8").callout(8)
       }
```
