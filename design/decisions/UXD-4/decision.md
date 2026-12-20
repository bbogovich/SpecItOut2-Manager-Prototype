---
id: UXD-4
title: Every app shows the whole inbox; decisions are taken in the owning app
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-2, F-SUITE-4]
source: [SRC-2#UXD-23]
hash: b0d461668782
pins: [definition@0.2.0]
---

D1: The inbox of every app lists every decision waiting on the acting role, from every app; a decision the current app owns opens its gate sheet in place, others show Open in <App>.
Y1: The person sees everything waiting in one place, wherever they are, but each gate keeps one home with the right evidence views, so no app needs the evidence views of another.
A1: Each app's inbox shows only its own decisions: rejected; the solo developer would check five inboxes.
A2: Any app can decide any gate: rejected; the evidence for a code review (diffs by requirement) or a design (compare) would have to be built into every app.
