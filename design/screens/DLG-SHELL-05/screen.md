---
id: DLG-SHELL-05
title: New issue
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SHELL
kind: Sheet
serves: [F-NAV-5]
satisfies: [F-NAV-5.AC1, F-NAV-5.AC2, F-NAV-5.AC3, F-NAV-5.AC4, F-NAV-5.AC5]
uses: [PAT-6, APP-6]
source: [SRC-2#DLG-SHELL-05, SRC-2#UXD-6]
hash: f42ece6a9b7e
pins: [definition@0.2.0]
refs: [DLG-CMN-04, SCR-DOC-01]
---

E1: Project | the project the issue is filed in, defaulting from the context | a pop-up of every project of the workspace; changing it changes the types offered
E2: Type | the issue types the project accepts (need, defect, question, task, spike) | a pop-up; types the project cannot take are not offered
E3: Title and description | text | the title is required; the description accepts chips and Markdown
E4: Quotation | the selected text or annotation the issue starts from, with its source reference | read-only; shown only when the issue began from a selection (PAT-6)
E5: Where it belongs | intake's proposal: a need goes to Define, a defect to Implement, an unclear passage to the repository that owns it | Check where it belongs runs intake; the person may keep or change the proposal
E6: File | the primary action | files the issue and shows its ID chip with Withdraw for ten minutes; disabled until title and project are set
S1: state draft: the person types → the draft is kept; it returns after quitting
S2: state redirected: intake proposes another project → the sheet shows both and the reason
S3: state failed: filing failed → the draft stays and a line names the failed command (DLG-CMN-04)
I1: entry: File ▸ New Issue (⇧⌘N) anywhere; "File issue" on a text selection, an annotation (SCR-DOC-01) or a failure
I2: ⌘↩ files; Esc keeps the draft and closes
A1: The proposal from intake is announced as a change to the project field
