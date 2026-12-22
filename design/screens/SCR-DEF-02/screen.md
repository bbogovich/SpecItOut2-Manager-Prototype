---
id: SCR-DEF-02
title: Feature detail
status: active
version: 0.1.2
rev: 3
maturity: draft
area: DEF
kind: View
serves: [F-DEF-2, F-DEF-1, F-DEF-3]
satisfies: [F-DEF-2.AC1, F-DEF-2.AC5, F-DEF-2.AC6, F-DEF-2.AC7, F-DEF-1.AC3]
uses: [APP-1, PAT-1, PAT-3, PAT-4, PAT-9]
source: [SRC-2#SCR-DEF-02, SRC-2#UXD-19]
hash: 6d34de609dbd
pins: [definition@0.2.0]
refs: [DLG-CMN-02, DLG-DEF-02, DLG-DEF-03, DLG-GATE-01, F-12, SCR-DEF-01, SCR-DEF-03, SCR-SHELL-06, SCR-TRC-01]
---

E1: Approve… | the Define gate for this item | primary and prominent; disabled with a reason on hover while a marker is unanswered, the check fails or the item is not at ready; opens the gate sheet (DLG-GATE-01)
E2: Version switch | Current, Agent draft, Changes | Current shows the approved wording; Agent draft the proposed wording; Changes the two together with changed clauses marked
E3: Clause list | goal, capabilities, acceptance criteria, use cases and personas of the item | each clause has an ID chip, a Comment… action and its marks: new, changed, supersedes
E4: Clarification markers | the agent's open questions with their options and the clause concerned | an answer is typed or chosen and saved as a comment; the last answer returns the item to the agent
E5: Comments | the issue's comments with author and role, and the reviewer's findings | read-only text; Comment… opens the composer (DLG-CMN-02); a stakeholder's comments never change state
E6: Inspector | the item's kind, base version, what it supersedes, and the items approval will make suspect | read-only; each chip opens its item; the suspect list is the one shown in the gate sheet
S1: state draft-in-progress: the agent is still drafting → the clause list is read-only with the agent's tab named; Approve… is disabled
S2: state waiting-on-you: markers exist → the markers pane is expanded and the header shows the count
S3: state changed-meanwhile: the draft changed since opening → a strip "Changed meanwhile" with Show changes (PAT-9)
S4: state read-only: the person is a contributing stakeholder → Approve… and Change request… are not shown; Comment… is
I1: entry: Return on a card of the board (SCR-DEF-01); an Inbox row (SCR-SHELL-06); a deep link `specitout://open?id=F-12`
I2: Change request… in the breadcrumb or Item menu opens DLG-DEF-02; Put on hold… and Withdraw… open DLG-DEF-03
I3: ⌘↩ opens the gate sheet on the item when Approve… is enabled (DLG-GATE-01)
I4: an ID chip opens the item in the Trace view (SCR-TRC-01) or here when it is a definition item
I5: Edit as change request… (V2) switches to the edit mode (SCR-DEF-03)
A1: The header is read as "Change request F-12.CR-2, ready, one question unanswered"; markers are announced as questions with their clause; the approve control states why it is disabled
