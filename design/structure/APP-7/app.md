---
id: APP-7
title: Deep links and hand-offs between apps
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-4]
source: [SRC-5#s25, SRC-6#s11, SRC-7#s11]
hash: 61d9a6ee0528
pins: [definition@0.2.0]
---

V1: navigation — Every app answers its own URL scheme: specitout://, builditout://, vibeitout://, mockitout://, architout://, each with open?workspace=…&project=…&id=… (an ID, a qualified citation, an issue #n or a page).
V2: navigation — An app opened by a link brings the window of that workspace forward, selects the project and shows the item; the opening app records itself so Back returns to it (PAT-8).
V3: navigation — When the owning app is not installed, the link opens in SpecItOut in a read-only view of the item with the command that does the work (W clause of its use case) and a link to install the app.
V4: navigation — Links in issues, comments and documents that name an ID open in the owning app; ⌘-click opens the item's trace instead (PAT-4).
V5: navigation — Every chip offers Copy link, which copies the item's deep link for use in a forge comment or a chat.
