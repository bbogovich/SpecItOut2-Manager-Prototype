---
id: SCR-IMPL-01
title: Queue by work item
status: active
version: 0.1.2
rev: 2
maturity: draft
area: IMPL
kind: View
serves: [F-IMPL-1, F-IMPL-2]
satisfies: [F-IMPL-1.AC1, F-IMPL-1.AC2, F-IMPL-1.AC3, F-IMPL-1.AC7]
uses: [PAT-2, PAT-4, PAT-9, APP-2, APP-6]
source: [SRC-2#SCR-IMPL-01]
hash: 8eadd18930f6
pins: [definition@0.2.0]
refs: [DLG-IMPL-01, DLG-IMPL-02, DLG-SESS-01, SCR-IMPL-02, SCR-REV-01]
---

E1: Work item groups | implementation issues grouped by work item, in the order `sio plan` records | a header shows the work item chip, title, a count per label and the group's next action; groups collapse
E2: Issue rows | `sio issues list` joined with `sio issues queue` | a row shows ID chip, title, priority, label pill, queue entry state and one next action button; needs-clarification rows are amber; a waiting row names the issue it waits for; Return opens the issue (SCR-IMPL-02)
E3: Batch band | a work item whose issues are at ready with no planned entries | reads 'Batch of 4 issues filed by queue-analyst, not accepted'; Accept batch… opens DLG-IMPL-01
E4: Queue controls | the entries of the queue and the plan | Run next starts the next runnable issue in a new session; Start queue runs entries in order, one new session each, and stops at the first question or failure; Add task opens a task issue form for the work item
E5: Needs review group | issues at triage or feedback-provided | Triage starts the issue-reviewer agent over them through DLG-SESS-01
E6: Next strip | derived from the rows above | one sentence naming the next action for the whole project, as a link that performs it
S1: state empty: no implementation issues → 'Nothing to implement'; spec-ready work items are listed with Decompose
S2: state stale: a refresh failed → banner naming the failed command with Retry and Show log (PAT-5)
S3: state waiting-on-person: every runnable issue waits for an answer or a review → the next strip lists the answers and reviews, and Start queue is disabled
S4: state running: a session holds an entry → its row shows the session dot and the issue is locked; Start queue shows 'Running · stops at first question'
I1: entry: Queue in the view picker (⌘1); the home view for the Developer (APP-8)
I2: Selecting a row shows the issue detail in the inspector (SCR-IMPL-02)
I3: ⌘↩ on a batch band or on a ready issue opens the sheet that decides it (DLG-IMPL-01, DLG-SESS-01); Esc closes it
I4: Answer… on an amber row opens DLG-IMPL-02; Review on an in-review work item opens Review (SCR-REV-01, ⌘3)
I5: Changes made elsewhere update rows within five seconds (PAT-9)
A1: Rows are read as 'Issue 41, Add call-time grid, ready, planned, next action Run'; label and entry state are text, not only colour
