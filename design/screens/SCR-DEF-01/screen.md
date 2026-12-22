---
id: SCR-DEF-01
title: Feature board
status: active
version: 0.1.2
rev: 2
maturity: draft
area: DEF
kind: View
serves: [F-DEF-3]
satisfies: [F-DEF-3.AC1, F-DEF-3.AC2, F-DEF-3.AC3, F-DEF-3.AC4]
uses: [APP-1, APP-6, ST-1, PAT-4]
source: [SRC-2#SCR-DEF-01, SRC-2#UXD-19]
hash: 0acce36d9e0e
pins: [definition@0.2.0]
refs: [DLG-DEF-01, DLG-DEF-02, DLG-DEF-03, F-10, SCR-DEF-02, UXR-DEF-001]
---

E1: Toolbar | New feature…, search by ID or title, filters for priority, release and overlay | New feature… opens the New feature sheet (DLG-DEF-01); filters narrow the cards without changing any state
E2: Board columns | the definition project's work items, derived from labels, queue entries and commits (ST-1) | six columns, New, Defined, Designing, Specifying, Implementing and testing, Accepted and delivered, each with a count; a column holds a card only when the item has reached that stage
E3: Status notice | fixed text | explains that cards move when the work moves; shown under the board and again when a drag is refused
E4: Why-here inspector | the selected card's stage cause: the label, queue entry or commit, what blocks it, and what moves it next | read-only; the primary action is Open feature
E5: Feature card | ID chip, title and overlay pills: blocked, suspect, on hold, architect review, bug count | a card has exactly one column; the context menu has Open, Change request…, Put on hold…, Withdraw… and Copy link
S1: state empty: no work item exists → "No features yet" with New feature…
S2: state loading: the first query is running → column skeletons, no counts
S3: state stale: a refresh failed → banner naming the failed command with Retry and Show log (PAT-5); cards stay as last read and are dimmed
S4: state read-only: the person is not the Product Owner of the project → New feature… and the card menu's actions are disabled with the reason on hover
I1: entry: Define in the view picker (⌘1), the home view of SpecItOut for the Product Owner (APP-8)
I2: Return on a card opens Feature detail (SCR-DEF-02); ⌘N opens New feature (DLG-DEF-01)
I3: dragging a card to another column is refused: the card returns and E3's text appears; there is no other way to set a stage (UXR-DEF-001)
I4: a card's Change request… opens DLG-DEF-02; Put on hold… and Withdraw… open DLG-DEF-03
I5: a card changes within five seconds of its issue changing in any app of the suite (PAT-9)
A1: A card is read as "Feature F-10, Share a sheet by link, Implementing and testing, blocked"; columns are lists with their counts; overlays are text, not colour alone
