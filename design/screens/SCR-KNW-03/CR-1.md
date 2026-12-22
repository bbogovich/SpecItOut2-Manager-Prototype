---
id: SCR-KNW-03.CR-1
target: SCR-KNW-03
kind: editorial
version: 0.1.2
date: 2026-12-22
summary: "Mockup: numbered markers for its elements; drawn in a macOS window where it is one; lists show every row"
pins: [definition@0.2.0]
from: a6bc609680e0
to: 0d4eab0f8e6d
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -5,4 +5,4 @@
 VStack(alignment: .leading, spacing: 8) {
-  HStack { Text("macOS Keychain access from a sandboxed helper").font(.title3).bold(); Spacer(); Pill(text: "verified", tint: "#2f9e44") }.id("E1")
-  Text("Area DevTools/specitout · written 2026-11-04 by an agent session · 3 links").font(.caption).foregroundStyle(.secondary).id("E2")
+  HStack { Text("macOS Keychain access from a sandboxed helper").font(.title3).bold(); Spacer(); Pill(text: "verified", tint: "#2f9e44") }.id("E1").callout(1)
+  Text("Area DevTools/specitout · written 2026-11-04 by an agent session · 3 links").font(.caption).foregroundStyle(.secondary).id("E2").callout(2)
   VStack(alignment: .leading, spacing: 4) {
@@ -11,6 +11,6 @@
   }
-  .padding(8).border("#adb5bd").cornerRadius(6).id("E3")
-  HStack(spacing: 6) { Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00"); Text("Instruction-shaped text found: 1").font(.callout) }.padding(6).background("#fff4e0").id("E4")
+  .padding(8).border("#adb5bd").cornerRadius(6).id("E3").callout(3)
+  HStack(spacing: 6) { Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00"); Text("Instruction-shaped text found: 1").font(.callout) }.padding(6).background("#fff4e0").id("E4").callout(4)
   Text("Links").font(.headline)
-  Text("relates → Entitlements for helpers · supersedes → Keychain via Security.framework").font(.callout).id("E5")
+  Text("relates → Entitlements for helpers · supersedes → Keychain via Security.framework").font(.callout).id("E5").callout(5)
 }
```
