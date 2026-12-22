---
id: DLG-SHELL-04
title: Re-entry note
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SHELL
kind: Sheet
serves: [F-NAV-3]
satisfies: [F-NAV-3.AC1, F-NAV-3.AC2, F-NAV-3.AC3, F-NAV-3.AC4]
uses: [PAT-7]
source: [SRC-2#DLG-SHELL-04, SRC-2#UXD-25]
hash: 898cd2225d60
pins: [definition@0.2.0]
refs: [DLG-CMN-04, UXD-7]
---

E1: Last note | the note left at the end of the previous sitting: where things stood, what was next, open questions, with its date and author | read-only when opening; editable when ending
E2: Where things stand | text | free text of a few lines; kept with the project's knowledge
E3: What is next | text | free text; each line may hold an ID chip
E4: Open questions | text | free text; a line starting with a chip becomes a link
E5: Agents still running | the sessions that will go on after the sitting | read-only list; shown only when sessions exist
E6: Draft with agent | a short agent session that reads the day's activity and writes a proposal into the three fields | the proposal is shown for editing and is kept only after Save (UXD-7)
E7: Save | the primary action when ending a sitting; Continue when starting | records the note; closes the sheet
S1: state starting: a previous note exists → E1 shown and Continue offered
S2: state ending: End Sitting (⇧⌘E) → E2…E4 editable, E6 and E7 offered
S3: state drafting: the agent is working → fields locked, "Drafting…" with Stop
S4: state draft failed: the session failed → the person's text is kept and a line names the failed command (DLG-CMN-04)
I1: entry: opening a workspace shows it once per sitting; Session ▸ End Sitting (⇧⌘E) or closing the last window of the workspace
I2: ⌘↩ saves or continues; Esc dismisses without saving and asks nothing
A1: The note's fields are labelled; the draft's arrival is announced
