---
id: APP-6
title: Parts every window shares
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-2, F-SUITE-3, F-SUITE-4]
source: [SRC-2#window-anatomy, SRC-9#sessions-list]
hash: 0e1665a919c7
pins: [definition@0.2.0]
---

W1: Sidebar (SCR-SHELL-02): Inbox and Activity; the workspace's products with their tiers; prototypes; Agents (every running session, with its state dot); Library (Docs, Vault, Reports — in apps other than SpecItOut these open SpecItOut or a read-only view).
W2: Toolbar: the app's name and the context pop-up (workspace ▸ project), the view picker, Acting as (hidden with one role), search (⌘K) and the inspector toggle.
W3: Inspector (⌥⌘I, SCR-SHELL-04): the selected item's trace, decisions with acting role and date, evidence and cost.
W4: Agent dock (⌃`, SCR-SESS-01): along the bottom, hidden until a session exists; one tab per session.
W5: Sheets for every form and every gate (DLG-GATE-01); one sheet at a time.
V1: navigation — Inbox (⇧⌘I) is the home view of every app; it lists the decisions of all apps and names the owner of each (UXD-4).
V2: navigation — Quick open (⌘K, DLG-SHELL-01) finds any ID, title, page or command across the workspace; an item owned by another app opens there (APP-7).
V3: navigation — Back and forward (⌘[ and ⌘]) cross app boundaries: returning from a sibling app is Back.
V4: navigation — Each window remembers its view, selection, inspector and dock per workspace and project.
W6: Keyboard, the same in every app: ⌘1…⌘8 views · ⇧⌘I Inbox · ⌘K quick open · ⌥⌘I inspector · ⌃` agent dock (⌃⌘1…⌃⌘9 its tabs) · ⌥⌘G Agents · ⌥⌘R Acting as · ⌥⌘K workspace and project · ⌥⌘O Open in the owning app · ⌘[ and ⌘] back and forward · ⌘R re-read · ⇧⌘N new issue · ⌃⌘N new window · ⌥⌘N new workspace · ⌥⇧⌘N new prototype · ⇧⌘R start an agent on the selection · ⇧⌘A annotate · ⌥⌘T trace · ⌘D diff · ⇧⌘V vault · ⇧⌘E end sitting · ⌘, settings.
W7: In sheets: ⌘↩ the primary action (Approve in a gate) · ⌥⌘↩ Request changes · ⌘⌫ Reject · Esc cancel. ⌘N in a view creates that view's item (a feature in Define). VibeItOut adds ⌥⌘P Play, ⌥⌘. Pause and ⌥⌘A Prompt about this.
