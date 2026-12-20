---
id: PAT-8
title: Hand-off to a sibling app
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-4]
source: [SRC-6#s11, SRC-7#s11]
hash: 1f897859ad80
pins: [definition@0.2.0]
---

R1: An action owned by another app reads "Open in <App>"; it opens that app on the item (APP-7) and the current app shows the item as "being worked on in <App>".
R2: When the other app's work changes the project (a draft, a label, a commit), the first app refreshes the item; nothing is passed back except through the project.
R3: Back (⌘[) in the other app returns to the item in the first app.
R4: The hand-off never requires both apps to stay open: the project is the only channel.
X1: SpecItOut feature F-12 → Open design in MockItOut → designer submits → SpecItOut shows the new design issue under F-12.
