---
id: SCR-SHELL-01.CR-3
target: SCR-SHELL-01
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: labels shown once; markers on buttons placed above them; widths that fit"
pins: [definition@0.2.0]
from: 39e63059df77
to: f1a6f02499b2
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
           Text("SpecItOut").font(.headline)
-          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2").callout(2, alignment: .topTrailing)
+          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2").callout(2, alignment: .top)
           Spacer()
@@ -19,3 +19,3 @@
           Spacer()
-          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4").callout(4, alignment: .topTrailing)
+          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4").callout(4, alignment: .top)
           ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5").callout(5, alignment: .topTrailing)
```
