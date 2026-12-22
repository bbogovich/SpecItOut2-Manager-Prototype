---
id: SCR-SHELL-06
title: "Inbox: awaiting my decision"
status: active
version: 0.1.2
rev: 3
maturity: draft
area: SHELL
kind: View
serves: [F-NAV-1, F-NAV-4]
satisfies: [F-NAV-1.AC1, F-NAV-1.AC2, F-NAV-1.AC3, F-NAV-1.AC4, F-NAV-1.AC7]
uses: [APP-6, PAT-1, PAT-8, PAT-9]
source: [SRC-2#SCR-SHELL-06, SRC-2#UXD-23]
hash: 2985b0abcb01
pins: [definition@0.2.0]
refs: [DLG-CMN-04, DLG-GATE-01, DLG-SHELL-02, F-12, SCR-SESS-01, SCR-SHELL-04, UC-NAV-08, UC-NAV-11, UXR-GEN-018]
---

E1: Header | the acting role and the number of decisions waiting on it, with a control to list all my roles | text and a pop-up; changing the role is DLG-SHELL-02
E2: Decision list | every decision waiting on the acting role in every project: items at ready for the role's gate, questions at needs-clarification, agents waiting, failed runs, suspects on my items | grouped by project, oldest waiting first; a row shows kind, ID chip, title, age and owning app
E3: Row owned elsewhere | a decision whose gate belongs to another app of the suite | the row shows the app's name and the button Open in <App>; selecting still shows the evidence (UC-NAV-11)
E4: Digest | after an unattended run: what ran, which checks passed, what waits (V2) | a collapsible strip above the list; absent when nothing ran unattended
E5: Evidence inspector | the selected row's item, its diff or report, checks and what deciding changes (SCR-SHELL-04) | read-only; the primary action is Decide… or Open in <App>
E6: Primary action | Decide… for a decision this app owns | ⌘↩ opens the gate sheet (DLG-GATE-01); the row leaves the list when the decision is recorded
S1: state empty: nothing waits → "Nothing waits on you as Developer" with the agents now working and the next gates they will reach
S2: state stale: a project's list could not be read → that project's group shows a banner naming the failed command with Retry and Show log (PAT-5, DLG-CMN-04)
S3: state evidence missing: a gate has no evidence yet → the row is marked "Evidence missing"; Decide… is not offered and the inspector says what produces it
S4: state changed meanwhile: a listed item changed → the row is marked "Changed"; the sheet will ask for a fresh review (PAT-9)
S5: state agents: an agent waits on a person → the row shows the question's first line and the button Answer… (SCR-SESS-01)
I1: entry: Inbox in the sidebar (⇧⌘I); the home view of every app (APP-6); opening from a notification selects the row
I2: ↑ and ↓ move through rows; ⌘↩ decides; Return opens the item in its home view; ⌥Return opens it in a new window
I3: a chained gate (UC-NAV-08) opens the sheet at step 1 of the following steps; the list shows a "chain of 3" tag on the first row
I4: a row owned by another app opens there with Open in <App> (⌥⌘O); if that app is not installed the item opens read-only here (UC-NAV-11)
A1: Rows are read as "Approve, feature F-12, CallSheet definition, waiting two days, SpecItOut"; an owner other than this app is spoken last
A2: The row's kind is written in text; its colour is never the only cue (UXR-GEN-018)
