---
id: DLG-INIT-03.CR-1
target: DLG-INIT-03
kind: editorial
version: 0.1.1
date: 2026-12-19
summary: Example forge account is fictional (ana-films)
pins: [definition@0.2.0]
from: 640326327706
to: 1a96946a2dfe
---

## Clauses

(none)

## Files

```diff
--- a/mockup.mockitdown
+++ b/mockup.mockitdown
@@ -15,3 +15,3 @@
   Text("Forge").font(.headline)
-  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (bbogovich/ShotList-Prototype, private)"); RadioButton("Stay local") }.id("E5")
+  RadioGroup("Forge", selection: "github") { RadioButton("Create a GitHub repository (ana-films/ShotList-Prototype, private)"); RadioButton("Stay local") }.id("E5")
   Text("Plan: repository, ShotList-Prototype.docs worktree on branch docs, branch issues, CLAUDE.md, .claude/settings.json enabling vibeitout").font(.caption).foregroundStyle(.secondary).id("E6").ref("F-INIT-3.AC2")
```
