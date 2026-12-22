---
id: SCR-DOC-03
title: Draft review
status: active
version: 0.1.2
rev: 2
maturity: draft
area: DOC
kind: View
serves: [F-DOC-3]
satisfies: [F-DOC-3.AC4, F-DOC-3.AC5]
uses: [PAT-3, PAT-6, ST-8]
source: [SRC-10#review-batches, SRC-9#spec-editor]
hash: 3fb7cd885658
pins: [definition@0.2.0]
refs: [UC-DOC-04, UC-SESS-03]
---

E1: Draft summary | the agent's `status.json` summary and the annotations it answers | read-only; round number; the dot of the session that drafts
E2: Comparison | the current page and the agent's draft, line by line | red for removed, green for added; each changed block can be collapsed; a banner appears if the page changed since the draft began
E3: Actions | the draft | Accept files it as an issue (UC-DOC-04); Revise… asks for more with another round; Discard deletes the draft
E4: Note | what Accept does | "Accept files a change request with this diff. No page is edited."
S1: state drafting: the agent has not finished → "Agent is drafting", dot and Stop; the comparison is empty
S2: state drafted: status is drafted → comparison and actions enabled
S3: state failed: status is failed → the agent's message with Retry and Show transcript
S4: state page changed: the page changed since the draft began → three-way comparison; Accept asks to confirm
S5: state waiting: the agent asked a question → "Waiting for you in the terminal" and the dock opens (UC-SESS-03)
I1: entry: after Ask agent to draft… (UC-DOC-04); a draft in the Inbox
I2: ⌘↩ accepts the draft; Esc closes the view and keeps the draft
A1: Changes are announced as "added paragraph" and "removed paragraph"
