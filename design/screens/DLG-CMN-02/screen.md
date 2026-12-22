---
id: DLG-CMN-02
title: Comment and reply
status: active
version: 0.1.2
rev: 3
maturity: draft
area: CMN
kind: Popover
serves: [F-GEN-1]
uses: [PAT-6, PAT-4]
source: [SRC-2#DLG-CMN-02]
hash: 0a81b215c807
pins: [definition@0.2.0]
refs: [DLG-CMN-04, SCR-DOC-01]
---

E1: Thread | earlier comments on the item or the passage, each with author (person or agent), role, time and text | read-only; replies are indented; a comment's chips open items
E2: Composer | text with chips and Markdown | Return adds a line; ⌘↩ sends; typing @ offers the people and agents of the project
E3: Kind | Feedback to agent or Comment for people | a segmented control; Feedback to agent sends the text to the issue and moves it to feedback-provided; Comment leaves its state alone
E4: Send | the primary action | disabled until text is entered; the comment is attributed to the person and the acting role
S1: state empty: no comments → "No comments yet" and the composer
S2: state failed: sending failed → the text is kept and a line names the failed command (DLG-CMN-04)
S3: state agent-only: the item's state does not accept feedback → Feedback to agent is not offered and a line says why
I1: entry: Comment on an item, a selected passage or an annotation (SCR-DOC-01); Reply on a comment
I2: ⌘↩ sends; Esc closes and keeps the unsent text as a draft
A1: Each comment is read as "ana as Product Owner, two days ago: …"; a reply as "Reply to …"
