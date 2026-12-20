---
id: UC-NAV-09
title: File an issue in any project
status: active
version: 0.1.0
rev: 0
maturity: draft
area: NAV
persona: [all]
actors: [issue-reviewer agent]
serves: [F-NAV-5]
realizes: [F-NAV-5.UC-1]
satisfies: [F-NAV-5.AC1, F-NAV-5.AC2, F-NAV-5.AC3, F-NAV-5.AC4, F-NAV-5.AC5]
screens: [DLG-SHELL-05]
source: [SRC-2#UC-NAV-09, SRC-2#UXD-6]
hash: 724f26fccbbe
pins: [definition@0.2.0]
---

G1: File an issue of any type in any project, and let intake send it to where it belongs.
P1: A workspace with projects is open; the person may file in the target project.
T1: The person chooses File ▸ New Issue (⇧⌘N), or "File issue" on a selection, annotation or failure.
S1: The New issue sheet opens with the project taken from the context (changeable), a type, a title and a description; a selection or annotation fills the quotation and the source reference (DLG-SHELL-05).
S2: The person writes the title and description; the draft is kept as they type.
S3: "Check where it belongs" runs intake: a need for new behaviour goes to Define, a defect to Implement, an unclear passage to the repository that owns it; the sheet shows the proposed project and type.
S4: The person confirms or changes the target and chooses File.
S5: The issue is filed; a banner names its ID chip and offers "Withdraw" for ten minutes.
X1: S4 — the target project cannot take the type (for example a defect in a definition tier) → the sheet names the allowed types and the proposed redirect.
X2: S4 — filing fails → the draft is kept and the problem names the failed command (DLG-CMN-04).
X3: S2 — the person quits → the draft is kept and reopens at the next launch.
O1: An issue exists at the first label of its tier (`triage`); the filer is recorded; an issue-reviewer agent may take it from there.
W1: `sio issues create …` (or `vio issues create …`; flags in `sio issues create --help`), with `--actor human:<alias>`.
