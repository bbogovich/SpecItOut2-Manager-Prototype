---
id: SRC-10
title: "MkDocs Viewer with annotations (native and Electron)"
recorded: 2026-12-19
---

> Recorded by reference: DevTools/MkDocsViewer (native SwiftUI, authoritative) and DevTools/MkDocsViewer-Electron (its port). Ideas carried over: serving a site through an overlay configuration that inherits the repository's and never changes it; a Markdown extension and hook that stamp data-source-line on every block and the source path on every page; an injected script that posts page, pick and select messages through a WKScriptMessageHandler; a review batch (open, reviewing, drafted, applying, applied) exchanged with an agent through request, draft and status.json files, with a diff and Accept, Revise or Discard. Gaps to close: block anchors only (no text-range anchors), no re-anchoring when the file changes, annotations private to the machine, one kind of annotation, no issue integration, MkDocs only. Cite as SRC-10#annotations.
