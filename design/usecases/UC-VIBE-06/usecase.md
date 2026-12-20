---
id: UC-VIBE-06
title: Read the as-built site and what changed
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
serves: [F-VIBE-5]
realizes: [F-VIBE-5.UC-1]
satisfies: [F-VIBE-5.AC1, F-VIBE-5.AC2, F-VIBE-5.AC3]
screens: [SCR-VIBE-03, SCR-DOC-01]
source: [SRC-4#14, SRC-4#16, SRC-10#annotations]
hash: e14566cf0cd2
pins: [definition@0.2.0]
---

G1: See what the prototype now says, and what is new since the last visit, without reading every page.
P1: A prototype is open; its documents have been built at least once.
T1: The person opens the Site view (⌘3), or clicks an ID chip anywhere.
S1: The view shows the as-built site of the tier last used (definition, design, specification or implementation), rebuilt from the documents (SCR-VIBE-03).
S2: Items changed since the person last looked carry a mark and the changed pages are listed in a strip "7 changed since 09:40" (SCR-VIBE-03).
S3: The person clicks a mark; the page opens at the item, with the change shown against the version at the last look (SCR-VIBE-03).
S4: The person clicks Compare versions… and picks two versions of a tier; the list of added, changed and retired items opens (SCR-VIBE-03).
S5: The person clicks Mark all as seen; the last-look pointer moves to the current versions (SCR-VIBE-03).
X1: S1 — the site build fails → the view shows the last good build with a banner naming `vio-docs build` and Show log (PAT-5).
X2: S2 — nothing changed → "Nothing changed since 09:40" and the last three changes.
O1: The last-look pointer is stored by the app per tier and per prototype; no document changes.
K1: No gate.
W1: `vio-docs build`, open `site/`; `vio-docs changes <from> <to> --tier definition` lists the items changed between two versions.
