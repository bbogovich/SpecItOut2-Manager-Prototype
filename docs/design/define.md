# Define features and changes

**App:** SpecItOut · **Stage:** Define · **Personas:** 

## Use cases

### UC-DEF-01 Capture a new feature idea { #uc-def-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | definition-author agent; definition-reviewer agent | — | [DLG-DEF-01](#dlg-def-01), [SCR-DEF-01](#scr-def-01), [SCR-SESS-01](sessions.md#scr-sess-01) | [FL-DEF-01](#fl-def-01) |

**Serves.** [F-DEF-1](../definition/features/define.md#f-def-1-capture-features-and-change-requests-from-a-brief) · **Satisfies.** F-DEF-1.AC1, F-DEF-1.AC4

**Goal.** File a proposed feature from a short brief and have an agent draft its criteria, goal-level use cases and personas.

**Preconditions.**

1. A definition project is open in the workspace and the person acts as Product Owner of it.
2. The definition has an issues store that can be reached (a forge that is offline files locally and syncs later).

**Trigger.** The person chooses New feature… in the board's toolbar (⌘N in the Define view) or Capture from the Inbox's empty-state suggestion.

**Main success scenario.**

1. The New feature sheet opens (DLG-DEF-01) with a Title, a Brief, a Priority and the personas the product already has.
2. The person writes the brief in plain words and chooses a priority; Title is suggested from the first sentence and can be changed.
3. The person presses File feature. The app creates a definition issue of type feature at triage with the brief quoted verbatim, and closes the sheet (SCR-DEF-01).
4. The new work item appears in the New column with the pill drafting (SCR-DEF-01).
5. The app starts the definition-author agent for the issue in an agent session; its tab opens in the dock and shows the skill sdd-define running (SCR-SESS-01).
6. The agent drafts criteria, goal-level use cases and personas on a working branch of the definition and records them (`sio change start`, `sio change record`); the definition-reviewer agent then adds its findings as a comment.
7. When the reviewer has finished, the agent labels the issue ready; the item enters the person's Inbox as "Review feature F-12" (SCR-SHELL-06).

**Alternatives and exceptions.**

- **3a** `sio issues create` fails (store locked, forge offline) → the sheet stays open with the failed command and Retry; nothing is filed and the brief is kept (PAT-5).
- **3b** the title matches an existing feature → the sheet shows the feature and asks whether to file a change request instead (UC-DEF-05).
- **6a** the agent has a question it cannot settle → it comments the question, labels the issue needs-clarification and the item shows in the Inbox as a question (UC-DEF-15).
- **5a** Claude is not yet trusted in the project folder → the dock shows that the session waits for the person to answer in the terminal and sends no prompt (the global rule on trust).

**Postconditions and record.** A definition issue of type feature exists at triage, then ready, with the brief verbatim in its body, the owner as author and the draft on a working branch; no label approved has been set. The filing is attributed `human:<alias>`; the agent's work is attributed `agent:definition-author` and `agent:definition-reviewer`.

**Gate.** No gate yet; the Define gate is decided in UC-DEF-04.

**Without the app.** In the definition project: `sio issues create --type feature --title "…" --body-file brief.md --priority medium --actor human:ana`, then the skill sdd-define in a Claude session; `sio issues list --label ready --type feature` shows what is waiting.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-02 Ingest requirements documents { #uc-def-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-04](#scr-def-04) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Turn source documents into proposed features and change requests, each traced to its source.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-03 Review an agent-drafted feature { #uc-def-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | definition-reviewer agent | — | [SCR-DEF-02](#scr-def-02), [SCR-DOC-03](docs.md#scr-doc-03), [DLG-CMN-02](dialogs.md#dlg-cmn-02) | [FL-DEF-01](#fl-def-01) |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers) · **Satisfies.** F-DEF-2.AC7

**Goal.** Read an agent's draft against the approved wording, with the reviewer's findings, and comment until it says what is wanted.

**Preconditions.**

1. A feature or change request is at ready (or triage while the agent drafts) and the person is its owner.

**Trigger.** The person opens the Inbox row "Review feature F-12" or selects the card on the board and presses Return.

**Main success scenario.**

1. Feature detail opens on the draft (SCR-DEF-02): header with ID chip, stage and overlays; the clauses (goal, capabilities, acceptance criteria), use cases and personas.
2. The person switches the clause list from Current to Agent draft; changed clauses are marked and the current wording sits beside the draft's (SCR-DEF-02, SCR-DOC-03).
3. The reviewer's findings are listed in the right pane with the clause each concerns; selecting one scrolls to the clause.
4. The person selects a clause and chooses Comment…, writes feedback and chooses whether it is a note to the agent or a request to revise; the comment composer closes (DLG-CMN-02).
5. For a request to revise, the issue is labelled feedback-provided and the agent is started again on the same issue; its tab shows the redraft (SCR-SESS-01).
6. When the agent labels the item ready again, the Inbox row returns with "revised" and the diff to the previous draft.

**Alternatives and exceptions.**

- **2a** there is no approved wording yet (a new feature) → the draft is shown alone, with every clause marked new.
- **5a** an agent session for the issue is already working → the comment is added and the agent is not started a second time.
- **1a** the draft changed since the person opened it → a strip "Changed meanwhile" offers Show changes (PAT-9).

**Postconditions and record.** Comments are recorded on the issue as comments by `human:<alias>`; the draft, the reviewer's findings and the person's comments remain as the item's history.

**Gate.** Reading and commenting are not a gate; the gate is UC-DEF-04.

**Without the app.** `sio issues show N --full`, `sio issues comments N`; `sio-docs show F-12 --prose` and `sio-docs lens F-12` for the draft; `sio issues comment N --body …` and `sio issues label N --set feedback-provided`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-04 Approve a feature { #uc-def-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-02](#scr-def-02), [DLG-GATE-01](dialogs.md#dlg-gate-01), [SCR-SHELL-06](shell.md#scr-shell-06) | [FL-DEF-01](#fl-def-01) |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers) · **Satisfies.** F-DEF-2.AC2, F-DEF-2.AC3, F-DEF-2.AC4, F-DEF-2.AC5

**Goal.** Decide the Define gate: approve the feature so that it becomes defined and its wording changes only by a change request.

**Preconditions.**

1. The feature is at ready, with the reviewer's pass, and has no unanswered clarification marker.
2. The person acts as Product Owner and owns the feature.

**Trigger.** The person presses Approve… in the feature detail (⌘↩), or ⌘↩ on the Inbox row (SCR-DEF-02, SCR-SHELL-06).

**Main success scenario.**

1. The gate sheet opens (DLG-GATE-01) listing the evidence: the draft, the reviewer's pass, the checker's result for the working branch, and the consequences of approval.
2. For a feature with no earlier version the consequences read "Becomes defined. Design issues will be filed for N user-interface items."
3. The person chooses Approve; the app labels the issue approved with `--actor human:<alias>` and records the acting role.
4. The app queues the apply entry for the issue; the agent applies the change set and the definition version moves; the issue is labelled applied and then closed (SCR-SESS-01).
5. The app runs the hand-off, which files one design issue for each changed user-interface item and one specification issue for each requirement-bearing item of the definition's targets.
6. The card moves to Designing or Specifying by derivation; it is never moved by the app (SCR-DEF-01).

**Alternatives and exceptions.**

- **1a** the evidence is incomplete (marker unanswered, check failing) → Approve is disabled and a hover says what is missing (PAT-1).
- **3a** the person chooses Request changes with a reason → the issue is labelled feedback-provided and the agent redrafts (UC-DEF-03).
- **3b** the person chooses Reject with a reason → the issue is closed as not planned with the reason as a comment.
- **4a** `sio change apply` fails (merge conflict) → the issue stays approved, the agent's tab shows the failure and the Inbox shows "Apply failed" with the log (PAT-5).
- **5a** the hand-off would write to a project that is not in the workspace → the app shows the dry-run output and the project to add; nothing is filed.

**Postconditions and record.** The issue carries approved by `human:<alias>` with the acting role; the definition version is raised by the chosen bump; a change record exists in the feature's folder; design and specification issues exist, stamped with the definition version.

**Gate.** The Define gate. Only the owning Product Owner decides it; evidence required: the draft, the reviewer's pass, no unanswered markers. An agent can never set approved (UXR-GEN-003).

**Without the app.** `sio issues label N --set approved --actor human:ana`, then `sio issues enqueue --action apply N` and the skill sdd-apply (or `sio change apply N --bump minor --summary "…"`), then `sio handoff --to ../CallSheet-Spec --tier definition` as a dry run and again with `--file`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-05 File a change request { #uc-def-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | definition-author agent; definition-reviewer agent; PER-ARC and PER-UX (told of suspects) | — | [SCR-DEF-02](#scr-def-02), [DLG-DEF-02](#dlg-def-02), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-DEF-05](#fl-def-05) |

**Serves.** [F-DEF-1](../definition/features/define.md#f-def-1-capture-features-and-change-requests-from-a-brief) · **Satisfies.** F-DEF-1.AC2, F-DEF-1.AC3, F-DEF-1.AC5, F-DEF-1.AC4

**Goal.** Ask for a change to an approved feature: additive, or a revision that names what it supersedes.

**Preconditions.**

1. The feature's wording is approved and applied (it is defined or later). A feature still proposed is changed through its own review, not by a change request.
2. The person acts as Product Owner and owns the feature. A contributing stakeholder may file; only the owner approves (UC-DEF-09).
3. The definition project is in the workspace and its issues store is reachable.

**Trigger.** The person chooses Change request… in the feature detail's breadcrumb, the Item menu, or the feature card's context menu.

**Main success scenario.**

1. The New change request sheet opens over the feature detail (DLG-DEF-02) with the feature's current acceptance criteria listed.
2. The person chooses Kind: Additive, which adds criteria, or Revision, which replaces criteria.
3. For a revision the person picks the criteria it supersedes from the current list; at least one.
4. The person writes a Summary and Why; Acceptance is optional (the agent drafts it from the summary); the person sets a Priority.
5. The person presses File change request. The app creates a definition issue of type change-request at triage, cites the feature and the superseded criteria, and closes the sheet.
6. The board shows the new work item F-12.CR-2 in New with the pill drafting, and the feature detail lists it (SCR-DEF-01, SCR-DEF-02).
7. The definition-author agent drafts the full wording as a change on a working branch; the definition-reviewer agent adds its findings. When both are done the issue is labelled ready and appears in the person's Inbox. A question to the person on the way is labelled needs-clarification; the answer is feedback-provided.
8. The person reads the draft (UC-DEF-03) and decides it in the gate sheet (UC-DEF-07). The sheet lists what approval will make suspect: the designs and requirements that cite the superseded criterion (DLG-GATE-01).
9. On approval the agent applies the change (`sio change start|record|validate|apply`), the definition version moves, the hand-off files a design issue for each changed user-interface item and a specification issue for each changed requirement, and the owners of suspect items are told.

**Alternatives and exceptions.**

- **2a** the person is unsure of the kind → the sheet explains both; Revision is required if any criterion is replaced.
- **3a** a revision names no criterion → File change request is disabled with "A revision must name what it supersedes" (the checker refuses it too).
- **3b** a superseded criterion is already superseded by an open change request → the sheet warns, naming that request; filing is allowed and the requests depend on each other.
- **5a** `sio` fails (store locked, forge offline) → the sheet stays open with the error and Retry; nothing is filed. With a forge offline the issue is filed locally and synced later.
- **5b** the feature has work in flight (specifying or later) → the sheet notes that the request is its own work item and its batches depend on the base's.
- **8a** the person requests changes with a reason → the issue returns to feedback-provided and the agent redrafts; rejecting closes the request as not planned.
- **8b** the person withdraws the request → UC-DEF-12.

**Postconditions and record.** A definition issue F-12.CR-2 exists with kind, supersedes, summary, why and priority and the definition version it was filed against; on approval a change record exists in the feature's folder, the definition version has moved, and citing items (including requirements that implement a superseded criterion) are suspect. The decision records the acting role.

**Gate.** Define gate, decided in UC-DEF-07 by the owning Product Owner; it needs the agent's draft and the reviewer's pass.

**Without the app.** `sdd-define` (the definition-author drafts from a description) or `sio issues create --type change-request …` in the definition project; the owner sets approved with `sio issues label N --set approved --actor human:ana`; the apply is `sio change apply N --bump minor --summary "…"`; `sio-docs suspects` lists what became suspect.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-06 Edit a feature as a change request { #uc-def-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-03](#scr-def-03) | — |

**Serves.** [F-DEF-1](../definition/features/define.md#f-def-1-capture-features-and-change-requests-from-a-brief)

**Goal.** Edit the feature's page directly; the difference becomes the body of a change request.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-07 Approve or reject a change request { #uc-def-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-02](#scr-def-02), [DLG-GATE-01](dialogs.md#dlg-gate-01) | [FL-DEF-05](#fl-def-05) |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers) · **Satisfies.** F-DEF-2.AC2, F-DEF-2.AC5

**Goal.** Approve or reject a change request; approval raises suspects on what cites the superseded criteria.

**Preconditions.**

1. The change request is at ready with the reviewer's pass and no unanswered marker.

**Trigger.** The person opens the change request's Inbox row or presses Approve… on its detail (⌘↩).

**Main success scenario.**

1. The gate sheet lists the change as a diff of criteria (superseded struck through, new in place) and the checker's result (DLG-GATE-01).
2. The sheet lists the suspects approval will raise: for each superseded criterion the designs, requirements and tests citing it, from `sio-docs suspects` for the draft's version (SCR-TRC-02).
3. The person chooses Approve, Request changes or Reject (reason required for the last two); approval proceeds as in UC-DEF-04 S3 to S6.

**Alternatives and exceptions.**

- **2a** nothing cites the superseded criteria → "No items cite these criteria" and the decision is unaffected.
- **3a** the change request is additive → the sheet says nothing is superseded and no suspects are raised.

**Postconditions and record.** The decision, its reason and the acting role are recorded; an approval leaves suspect flags on every citing item and one design or specification issue per changed item.

**Gate.** Define gate; the owning Product Owner only; agents never approve.

**Without the app.** `sio-docs suspects`, `sio-docs lens F-12.AC2` before; `sio issues label N --set approved --actor human:ana`; `sio issues close N --reason not_planned` to reject.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-08 Manage personas { #uc-def-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-05](#scr-def-05) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Create and revise the product's personas with their evidence.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-09 Comment as a contributing stakeholder { #uc-def-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-02](#scr-def-02), [DLG-CMN-02](dialogs.md#dlg-cmn-02) | — |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers) · **Satisfies.** F-DEF-2.AC6

**Goal.** Comment on a feature the person does not own, so that the owner sees the view without it changing the feature's state.

**Preconditions.**

1. A feature or change request is under review and the person is a stakeholder of the project but not its owner.

**Trigger.** The person opens the feature (deep link, board) and selects a clause or the feature as a whole.

**Main success scenario.**

1. Feature detail opens; the person chooses Comment… on a clause (SCR-DEF-02).
2. The comment composer opens (DLG-CMN-02); the person writes the comment and chooses Post.
3. The comment is recorded on the issue under the person's name; the owner sees it in the Inbox as "New comment on F-12".

**Alternatives and exceptions.**

- **1a** the person is the owner → the composer also offers Request revision (UC-DEF-03).
- **2a** the person presses Approve… → the control is not shown; the gate belongs to the owner.

**Postconditions and record.** The comment is stored with its author and acting role; the feature's state is unchanged.

**Gate.** None. Only the owning Product Owner decides.

**Without the app.** `sio issues comment N --body "…" --actor human:ben`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-10 Resolve a stakeholder conflict { #uc-def-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [DLG-DEF-04](#dlg-def-04) | — |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers)

**Goal.** A named tie-breaker decides between stakeholders who disagree, and the decision is recorded.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-11 Put a work item on hold or resume it { #uc-def-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [DLG-DEF-03](#dlg-def-03), [SCR-DEF-01](#scr-def-01) | — |

**Serves.** [F-DEF-4](../definition/features/define.md#f-def-4-hold-resume-and-withdraw-work-items) · **Satisfies.** F-DEF-4.AC1, F-DEF-4.AC2

**Goal.** Put a work item on hold so that it leaves the active stages, and resume it in the same state.

**Preconditions.**

1. The work item is in a stage before Accepted and is not already on hold or withdrawn.

**Trigger.** The person chooses Put on hold… in the card's context menu or the feature detail's Item menu.

**Main success scenario.**

1. The Hold or withdraw sheet opens on Hold (DLG-DEF-03) showing the item, its stage and its open downstream issues.
2. The person writes a reason and may set a date to be reminded; presses Put on hold.
3. The app labels the definition issue deferred and each open downstream issue it owns deferred (`sio issues label`); the card shows the on-hold overlay in its stage (SCR-DEF-01).
4. To resume, the person chooses Resume in the card's context menu; the deferred labels are replaced by the labels the issues had before.

**Alternatives and exceptions.**

- **3a** a downstream issue is in progress under a running queue entry → it is locked; the sheet shows the lock and holds the other issues; the entry is cancelled only on the person's choice (`sio issues cancel`).
- **4a** an upstream change since the hold made the item suspect → it resumes with the suspect overlay and the Inbox row reads "Resumed with changes".

**Postconditions and record.** A comment with the reason and the acting role is recorded; the previous labels are kept in the issue's history so that resume restores them.

**Gate.** None.

**Without the app.** `sio issues label N --set deferred --actor human:ana`, comment the reason, and later `sio issues label N --set <previous>`. Holding a work item as one object needs a client command not yet in the plugins (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-12 Withdraw a work item { #uc-def-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | PER-DEV (told of merged code) | — | [DLG-DEF-03](#dlg-def-03), [DLG-CMN-03](dialogs.md#dlg-cmn-03) | — |

**Serves.** [F-DEF-4](../definition/features/define.md#f-def-4-hold-resume-and-withdraw-work-items) · **Satisfies.** F-DEF-4.AC3, F-DEF-4.AC4

**Goal.** Withdraw a work item; downstream issues close as not planned and merged code is reported to the developer.

**Preconditions.**

1. The work item is not delivered.

**Trigger.** The person chooses Withdraw… in the card's context menu or in the Item menu of its detail.

**Main success scenario.**

1. The Hold or withdraw sheet opens on Withdraw (DLG-DEF-03) with the reason field required.
2. The sheet lists the consequences: the downstream issues that will close as not planned, and any change already merged, each with its repository and commit.
3. The person presses Withdraw…; a confirmation names the count of issues and merged changes (DLG-CMN-03); the person confirms.
4. The app closes the definition issue and each downstream issue with `sio issues close --reason not_planned` and a comment citing the withdrawal; the card leaves the board.
5. For merged changes the app files a comment on the developer's implementation issue and puts a note in the developer's Inbox: "F-12 withdrawn; merged code remains".

**Alternatives and exceptions.**

- **4a** a downstream issue is locked by a running queue entry → the app cancels the entry first (`sio issues cancel`) after the person confirms.
- **2a** nothing is downstream → the consequences read "No issues depend on this item".

**Postconditions and record.** The issues are closed not_planned with the reason and acting role; the item is reported as withdrawn in release notes if it had been planned for a release.

**Gate.** Confirmation, not a gate.

**Without the app.** `sio issues cancel`, `sio issues close N --reason not_planned --actor human:ana` for each issue the item owns. A single withdraw command needs a client command not yet in the plugins (UXQ-1).

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-13 Follow progress on the feature board { #uc-def-13 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-01](#scr-def-01), [SCR-DEF-02](#scr-def-02) | — |

**Serves.** [F-DEF-3](../definition/features/define.md#f-def-3-follow-work-items-by-derived-status) · **Satisfies.** F-DEF-3.AC1, F-DEF-3.AC2, F-DEF-3.AC3, F-DEF-3.AC4, F-DEF-3.AC5

**Goal.** See every work item in its derived stage, with blocked, suspect, split and on-hold overlays.

**Preconditions.**

1. A definition project is open.

**Trigger.** The person opens the Define view (⌘1) of SpecItOut, which is the product owner's home.

**Main success scenario.**

1. The board shows six columns New, Defined, Designing, Specifying, Implementing and testing, Accepted and delivered, each card an ID chip, a title and its overlays (SCR-DEF-01).
2. The person filters by priority, release or overlay, and searches by ID or title.
3. The person selects a card; the inspector shows why it is in its column: the label, queue entry or commit that put it there and the next thing that moves it (SCR-SHELL-04).
4. The person presses Return to open the feature detail (SCR-DEF-02).
5. The person tries to drag a card to another column; the card springs back and a notice says "Status follows the work. This card moves when its issue changes."

**Alternatives and exceptions.**

- **1a** nothing is filed yet → the board shows "No features yet" with New feature….
- **1b** a refresh fails → a banner names the failed command with Retry and Show log (PAT-5).
- **3a** an item is blocked → the inspector names the blocking item as a chip that opens it.

**Postconditions and record.** Nothing is written.

**Gate.** None.

**Without the app.** `sio issues list --type feature --state open` and `sio issues list --type change-request` in the definition project, `sio issues show N`, `sio issues queue`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-14 Plan the roadmap and releases { #uc-def-14 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-06](#scr-def-06) | — |

**Serves.** [F-DEF-3](../definition/features/define.md#f-def-3-follow-work-items-by-derived-status)

**Goal.** Order features and assign them to planned releases.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-15 Answer an agent's clarification markers on a draft { #uc-def-15 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | definition-author agent | — | [SCR-DEF-02](#scr-def-02), [SCR-SHELL-06](shell.md#scr-shell-06) | [FL-DEF-01](#fl-def-01) |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers) · **Satisfies.** F-DEF-2.AC1

**Goal.** Answer the blocking clarification markers on a draft; the draft cannot be approved until they are answered.

**Preconditions.**

1. A draft carries at least one clarification marker; its issue is labelled needs-clarification.

**Trigger.** The person opens the Inbox row "Answer question on F-12" (SCR-SHELL-06).

**Main success scenario.**

1. Feature detail opens at the first marker; the marker's question, the agent's options and the clause it concerns are shown inline (SCR-DEF-02).
2. The person types an answer in the marker's field, or picks one of the agent's options; saves it as a comment.
3. When the last marker is answered the app labels the issue feedback-provided and starts the definition-author agent again; the Inbox row leaves.
4. The agent revises the draft, removes the markers and returns the issue to ready.

**Alternatives and exceptions.**

- **2a** the person does not know → "Ask someone" shares the marker's link with a stakeholder, who answers as a comment (UC-DEF-09).
- **3a** a marker remains → Approve… stays disabled and says "2 questions unanswered".

**Postconditions and record.** Each answer is a comment by `human:<alias>`; markers are removed from the draft by the agent, not by the app.

**Gate.** None; but approval is blocked while a marker remains (UC-DEF-04 X1).

**Without the app.** `sio issues comments N` shows the agent's question; `sio issues comment N --body "…"`, then `sio issues label N --set feedback-provided`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-16 Confirm the agent understood (full-automatic) { #uc-def-16 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | — | — | [SCR-DEF-02](#scr-def-02), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-DEF-2](../definition/features/define.md#f-def-2-review-and-approve-drafts-and-answer-clarification-markers)

**Goal.** Review the agent's restatement, decomposition, specification delta and allocation, override the allocation if needed, and approve the one decision that authorises a full-automatic run.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-17 Edit the definition's overview pages and glossary { #uc-def-17 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-08](#scr-def-08) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Edit the purpose, product, users, concepts, principles, roadmap and glossary pages with a revision row, approved by the owner.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-18 Declare the definition stable (1.0.0) { #uc-def-18 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-08](#scr-def-08), [DLG-GATE-01](dialogs.md#dlg-gate-01) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Confirm the stability conditions and release 1.0.0 so that specification work for a first release can start.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-19 Set prerequisites between features { #uc-def-19 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-02](#scr-def-02), [SCR-DEF-06](#scr-def-06) | — |

**Serves.** [F-DEF-3](../definition/features/define.md#f-def-3-follow-work-items-by-derived-status)

**Goal.** Name the features a feature requires; a changed prerequisite makes its dependents suspect.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-20 Re-ingest a revised source document { #uc-def-20 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-04](#scr-def-04) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Ingest a new revision of a source, see the differences, and see the features citing changed passages flagged suspect.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-21 Run a research spike { #uc-def-21 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [DLG-DEF-05](#dlg-def-05) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Ask one time-boxed question and get a sourced context page and, when it settles a decision, a decision record.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-DEF-22 Start a stakeholder document from a base template { #uc-def-22 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-PO | — | — | [SCR-DEF-04](#scr-def-04) | — |

**Serves.** [F-DEF-5](../definition/features/define.md#f-def-5-ingest-sources-run-research-spikes-and-maintain-the-definitions-context)

**Goal.** Get the product-vision, feature-request, change-request, slide-deck or mockup-sheet template so that ingest maps the document one to one.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-DEF-01 Capture and approve a feature { #fl-def-01 }

Use case [UC-DEF-01](#uc-def-01), [UC-DEF-03](#uc-def-03), [UC-DEF-15](#uc-def-15), [UC-DEF-04](#uc-def-04) · screens [DLG-DEF-01](#dlg-def-01), [SCR-DEF-01](#scr-def-01), [SCR-SESS-01](sessions.md#scr-sess-01), [SCR-DEF-02](#scr-def-02), [SCR-DOC-03](docs.md#scr-doc-03), [DLG-CMN-02](dialogs.md#dlg-cmn-02), [SCR-SHELL-06](shell.md#scr-shell-06), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Product owner files a brief"])
  N2["File feature (issue at triage)"]
  N3["definition-author drafts; definition-reviewer comments"]:::agent
  N4{"Clarification markers?"}
  N5["Owner answers the markers"]
  N6["Author revises the draft and returns it to ready"]:::agent
  N7["Owner reads the draft against the approved wording"]
  N8{"Decision?"}
  N9[["Define gate: approve"]]:::gate
  N10["Apply: sio change apply moves the definition version"]:::agent
  N11["sio handoff files design and specification issues"]:::agent
  N12(["Defined; design and specification issues exist"]):::done
  N13(["Rejected; closed as not planned"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 -- "yes" --> N5
  N4 -- "no" --> N7
  N5 --> N6
  N6 --> N4
  N7 --> N8
  N8 -- "approve" --> N9
  N8 -- "request changes" --> N3
  N8 -- "reject" --> N13
  N9 --> N10
  N10 --> N11
  N11 --> N12
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The path of a feature from a brief to a defined feature. The agent never decides; the gate is the owner's.

### FL-DEF-05 File a change request { #fl-def-05 }

Use case [UC-DEF-05](#uc-def-05), [UC-DEF-07](#uc-def-07) · screens [SCR-DEF-02](#scr-def-02), [DLG-DEF-02](#dlg-def-02), [DLG-GATE-01](dialogs.md#dlg-gate-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Owner on the feature detail"])
  N2["Change request… opens the sheet"]
  N3{"Kind?"}
  N4["Summary, why, priority; acceptance optional"]
  N5["Pick the superseded criteria"]
  N6{"At least one superseded?"}
  N7["File is disabled: a revision must name what it supersedes"]
  N8{"sio succeeded?"}
  N9["F-12.CR-2 appears in New, drafting"]
  N10["Error in the sheet; Retry"]
  N11["definition-author drafts wording; definition-reviewer comments"]:::agent
  N12["Owner reads the draft; ready is in the Inbox"]
  N13{"Decision?"}
  N14[["Define gate: shows the suspects it will raise"]]:::gate
  N15["Apply change set; definition version moves; hand-off; suspects raised"]:::agent
  N16(["Withdrawn (UC-DEF-12)"]):::done
  N17(["Change request approved and applied"]):::done
  N1 --> N2
  N2 --> N3
  N3 -- "additive" --> N4
  N3 -- "revision" --> N5
  N4 --> N8
  N5 --> N6
  N6 -- "yes" --> N4
  N6 -- "no" --> N7
  N7 --> N5
  N8 -- "yes" --> N9
  N8 -- "no" --> N10
  N9 --> N11
  N10 --> N8
  N11 --> N12
  N12 --> N13
  N13 -- "approve" --> N14
  N13 -- "request changes" --> N11
  N13 -- "withdraw" --> N16
  N14 --> N15
  N15 --> N17
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** Worked example of a change request, drawn from the proposal's flow. A revision must name what it supersedes.

## Screens and dialogs

### DLG-DEF-01 New feature { #dlg-def-01 }

**Kind:** Sheet · **Use cases:** [UC-DEF-01](#uc-def-01), [UC-DEL-05](deliver.md#uc-del-05) · **Status:** draft

**Purpose.** A sheet over the feature board or the feature detail.

**Mockup.**

```mockitdown
import SwiftUI
@Screen(title: "New feature", id: "DLG-DEF-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("New feature").font(.title3)
  Text("CallSheet ▸ Definition 0.4.0").font(.caption).foregroundStyle(.secondary)
  Form {
    TextField("Title", text: "Export a call sheet as PDF").id("E1").callout(1, alignment: .topTrailing)
    TextEditor(text: "People who cannot open the app need the sheet as a file. They should get one page per day, readable on a phone.").frame(height: 110).id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-1.AC1")
    Picker("Priority", selection: "Medium") { Text("High"); Text("Medium"); Text("Low") }.id("E3").callout(3, alignment: .topTrailing)
    Picker("Personas", selection: "Production coordinator") { Text("Production coordinator"); Text("Crew member") }.id("E4").callout(4, alignment: .topTrailing)
  }
  Text("An agent drafts criteria, use cases and personas from the brief. Nothing is approved until you decide it.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("File feature").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16).frame(width: 520)
```

**States.**

- state failed: the filing command failed → the sheet stays open, the error and the failed command are shown with Retry; nothing is filed and the text is kept (PAT-5)
- state duplicate: the title matches an existing feature → a notice names it and offers Change request… instead

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Title | suggested from the first sentence of the brief | editable; required |
| Brief | free text, a few sentences | kept verbatim as the origin of the feature; required; markdown allowed |
| Priority | high, medium, low | defaults to medium |
| Personas | the personas of the product | optional; the agent proposes new ones when none fit |
| File feature | creates the definition issue | primary; disabled while Title or Brief is empty; filing creates a feature issue at triage, closes the sheet and starts the definition-author agent |

</div>

**Entry and exit.**

- entry: New feature… on the board (⌘N), SCR-DEF-01
- Cancel or Esc closes the sheet; a draft with text asks to keep it as an unfiled draft
- ⌘↩ files the feature when the primary action is enabled

### DLG-DEF-02 New change request { #dlg-def-02 }

**Kind:** Sheet · **Use cases:** [UC-DEF-05](#uc-def-05), [UC-DEL-05](deliver.md#uc-del-05), [UC-ARC-05](architect.md#uc-arc-05) · **Status:** draft

**Purpose.** A sheet over the feature board or the feature detail.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "New change request", id: "DLG-DEF-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("New change request").font(.title3); Spacer(); IDChip(id: "F-12") }
  Text("Call times per department · defined at 0.4.0").font(.caption).foregroundStyle(.secondary)
  SegmentedControl(items: ["Additive", "Revision"], selected: "Revision").id("E1").callout(1, alignment: .topTrailing)
  Text("Supersedes").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Checkbox("F-12.AC1  A sheet shows a call time per shoot day.", isOn: false)
    Checkbox("F-12.AC2  A call time is set per sheet.", isOn: true)
    Checkbox("F-12.AC3  A call time can be copied to the next day.", isOn: false)
  }.id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-1.AC2")
  Form {
    TextField("Summary", text: "Call times are set per department").id("E3").callout(3, alignment: .topTrailing)
    TextEditor(text: "Crews start at different times; one time per sheet means the sheet is wrong for most people.").frame(height: 60).id("E4").callout(4, alignment: .topTrailing)
    Picker("Priority", selection: "High") { Text("High"); Text("Medium") }
  }
  Text("A revision must name what it supersedes.").font(.caption).foregroundStyle(.secondary)
  HStack { Spacer(); Button("Cancel"); Button("File change request").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top) }
}
.padding(16).frame(width: 560)
```

**States.**

- state failed: the filing command failed → the sheet stays open with the error and Retry; nothing is filed (PAT-5)
- state in-flight: the feature is specifying or later → a note says the request is its own work item and its batches depend on the base's

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Kind | Additive or Revision | Additive adds criteria; Revision replaces criteria and enables E2; the sheet explains both when the person is unsure |
| Supersedes | the feature's current acceptance criteria | shown for Revision; at least one must be ticked; a criterion already superseded by an open change request carries a warning naming it |
| Summary | one line | required; becomes the change request's title |
| Why | free text | required; says the reason, not the wording |
| File change request | creates the definition issue | primary; disabled for a Revision that supersedes nothing, with "A revision must name what it supersedes"; files a change-request issue at triage and closes the sheet |

</div>

**Entry and exit.**

- entry: Change request… in the feature detail's breadcrumb, the Item menu or a card's context menu (SCR-DEF-02, SCR-DEF-01)
- Cancel or Esc closes; ⌘↩ files when enabled

### DLG-DEF-03 Hold or withdraw work item { #dlg-def-03 }

**Kind:** Sheet · **Use cases:** [UC-DEF-11](#uc-def-11), [UC-DEF-12](#uc-def-12) · **Status:** draft

**Purpose.** A sheet over the feature board or the feature detail.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Hold or withdraw work item", id: "DLG-DEF-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Withdraw work item").font(.title3); Spacer(); IDChip(id: "F-13") }
  SegmentedControl(items: ["Put on hold", "Withdraw"], selected: "Withdraw").id("E1").callout(1, alignment: .topTrailing)
  TextEditor(text: "Weather is now out of scope for the first release.").frame(height: 60).id("E2").callout(2, alignment: .topTrailing)
  Text("Withdrawing will").font(.headline)
  VStack(alignment: .leading, spacing: 4) {
    Text("Close as not planned: design issue #31, specification issue #12").font(.caption)
    Text("Cancel the queue entry for #44 (planned)").font(.caption)
    Text("Report merged code to the developer: CallSheet-macOS 3e9a1c2").font(.caption).foregroundStyle("#e03131")
  }.padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing).ref("F-DEF-4.AC3")
  HStack { Spacer(); Button("Cancel"); Button("Withdraw…").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top) }
}
.padding(16).frame(width: 520)
```

**States.**

- state locked-issue: a downstream issue is held by a running queue entry → the list says so and offers to cancel the entry as part of the action
- state failed: a command failed part way → the sheet lists what was done and what was not, with Retry for the rest (PAT-5)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Mode | Put on hold or Withdraw | hold needs a reason and may take a date for a reminder; withdraw needs a reason |
| Reason | free text | required in both modes; recorded as a comment with the acting role |
| Consequences | the item's open downstream issues, queue entries and merged changes | read-only list; each issue shows the state it will leave; merged changes are marked in red with their commit |
| Primary action | Put on hold or Withdraw… | Withdraw… opens a confirmation (DLG-CMN-03) that counts the issues and changes; hold acts at once |

</div>

**Entry and exit.**

- entry: Put on hold… or Withdraw… in a card's context menu (SCR-DEF-01) or the Item menu of the feature detail (SCR-DEF-02)
- Resume is a menu item on a held card; it acts at once and restores the previous labels

### DLG-DEF-04 Tie-break decision { #dlg-def-04 }

**Kind:** Sheet · **Use cases:** [UC-DEF-10](#uc-def-10) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: Tie-break… on a feature with conflicting stakeholder comments (UC-DEF-10)

### DLG-DEF-05 Research spike { #dlg-def-05 }

**Kind:** Sheet · **Use cases:** [UC-DEF-21](#uc-def-21) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: New research spike… in the Define view (UC-DEF-21)

### SCR-DEF-01 Feature board { #scr-def-01 }

**Kind:** View · **Use cases:** [UC-DEF-01](#uc-def-01), [UC-DEF-11](#uc-def-11), [UC-DEF-13](#uc-def-13) · **Status:** draft

**Purpose.** The board is the product owner's home. Each card sits where its issue's labels, queue entries and commits put it.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature board — SpecItOut", id: "SCR-DEF-01", device: .desktop, chrome: "macos")

struct BoardCard: View {
  var id: String
  var title: String
  var pills: [String] = []
  var tint: String = "#868e96"
  var body: some View {
    VStack(alignment: .leading, spacing: 4) {
      HStack(spacing: 4) { IDChip(id: id) }
      Text(title).font(.caption)
      HStack(spacing: 3) { ForEach(pills) { p in Pill(text: p, tint: tint) } }
    }
    .padding(6).border(.separator).cornerRadius(6).frame(maxWidth: .infinity, alignment: .leading)
  }
}

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.4.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Features").font(.title2)
      Spacer()
      SearchField("Filter by ID or title")
      Picker("Priority", selection: "All") { Text("All"); Text("High") }.pickerStyle(.menu)
      Button("New feature…", systemImage: "plus").buttonStyle(.borderedProminent)
    }.id("E1").callout(1, alignment: .topTrailing)
    HStack(alignment: .top, spacing: 6) {
      VStack(alignment: .leading, spacing: 6) {
        Text("New · 2").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-14", title: "Export a call sheet as PDF", pills: ["drafting"], tint: "#868e96")
        BoardCard(id: "F-12.CR-2", title: "Call times per department", pills: ["ready"], tint: "#f08c00")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Defined · 1").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-13", title: "Weather on the sheet", pills: ["on hold"], tint: "#868e96")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Designing · 1").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-11", title: "Crew contact list", pills: ["suspect"], tint: "#e8590c")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Specifying · 1").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-12", title: "Call times per department", pills: ["architect review"], tint: "#7048e8")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Implementing · 2").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-9", title: "Shoot day calendar", pills: ["2 bugs"], tint: "#e03131")
        BoardCard(id: "F-10", title: "Share a sheet by link", pills: ["blocked"], tint: "#e03131")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Accepted · 3").font(.caption).foregroundStyle(.secondary)
        BoardCard(id: "F-7", title: "Location notes", pills: ["v1.2.0"], tint: "#868e96")
        BoardCard(id: "F-8", title: "Cast and crew roster", pills: ["accepted"], tint: "#2f9e44")
      }.frame(maxWidth: .infinity, alignment: .topLeading)
    }
    .id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-3.AC1")
    Text("Status follows the work: a card moves when its issue, queue entry or commit changes, never by dragging.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing).ref("F-DEF-3.AC2")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-10 is here").font(.headline)
    HStack { IDChip(id: "F-10"); Pill(text: "blocked", tint: "#e03131") }
    Text("Implementing: issue #38 in-progress").font(.caption)
    Text("Blocked by #41 (in-review)").font(.caption).foregroundStyle(.secondary)
    Text("Next: review approved, then verified").font(.caption).foregroundStyle(.secondary)
    Button("Open feature").buttonStyle(.borderedProminent)
  }
  .padding(10).frame(width: 240).id("E4").callout(4, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Definition author · F-14", "Terminal"], lines: ["⏺ sdd-define F-14  drafting criteria", "⏺ sio change record 47 --kind additive --summary \"PDF export\"", "  waiting for definition-reviewer"])
}
```

**States.**

- state empty: no work item exists → "No features yet" with New feature…
- state loading: the first query is running → column skeletons, no counts
- state stale: a refresh failed → banner naming the failed command with Retry and Show log (PAT-5); cards stay as last read and are dimmed
- state read-only: the person is not the Product Owner of the project → New feature… and the card menu's actions are disabled with the reason on hover

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Toolbar | New feature…, search by ID or title, filters for priority, release and overlay | New feature… opens the New feature sheet (DLG-DEF-01); filters narrow the cards without changing any state |
| Board columns | the definition project's work items, derived from labels, queue entries and commits (ST-1) | six columns, New, Defined, Designing, Specifying, Implementing and testing, Accepted and delivered, each with a count; a column holds a card only when the item has reached that stage |
| Status notice | fixed text | explains that cards move when the work moves; shown under the board and again when a drag is refused |
| Why-here inspector | the selected card's stage cause: the label, queue entry or commit, what blocks it, and what moves it next | read-only; the primary action is Open feature |
| Feature card | ID chip, title and overlay pills: blocked, suspect, on hold, architect review, bug count | a card has exactly one column; the context menu has Open, Change request…, Put on hold…, Withdraw… and Copy link |

</div>

**Entry and exit.**

- entry: Define in the view picker (⌘1), the home view of SpecItOut for the Product Owner (APP-8)
- Return on a card opens Feature detail (SCR-DEF-02); ⌘N opens New feature (DLG-DEF-01)
- dragging a card to another column is refused: the card returns and E3's text appears; there is no other way to set a stage (UXR-DEF-001)
- a card's Change request… opens DLG-DEF-02; Put on hold… and Withdraw… open DLG-DEF-03
- a card changes within five seconds of its issue changing in any app of the suite (PAT-9)

### SCR-DEF-02 Feature detail { #scr-def-02 }

**Kind:** View · **Use cases:** [UC-DEF-03](#uc-def-03), [UC-DEF-04](#uc-def-04), [UC-DEF-05](#uc-def-05), [UC-DEF-07](#uc-def-07), [UC-DEF-09](#uc-def-09), [UC-DEF-13](#uc-def-13), [UC-DEF-15](#uc-def-15), [UC-DEF-16](#uc-def-16), [UC-DEF-19](#uc-def-19), [UC-ARC-05](architect.md#uc-arc-05) · **Status:** draft

**Purpose.** The detail of one feature or change request, where the owner reads, answers and decides.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Feature detail — SpecItOut", id: "SCR-DEF-02", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ Definition", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "  Definition 0.4.0", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Features ▸").font(.caption).foregroundStyle(.secondary)
      IDChip(id: "F-12.CR-2")
      Text("Call times per department").font(.title3)
      Pill(text: "New", tint: "#868e96")
      Pill(text: "ready", tint: "#f08c00")
      Pill(text: "1 question", tint: "#e03131")
      Spacer()
      Button("Change request…")
      Button("Approve…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .top).ref("F-DEF-2.AC1")
    }
    SegmentedControl(items: ["Current", "Agent draft", "Changes"], selected: "Agent draft").id("E2").callout(2, alignment: .topTrailing).ref("F-DEF-2.AC7")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("Acceptance criteria").font(.headline)
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC2"); Text("A call time is set per department, not per sheet.").font(.callout); Pill(text: "supersedes", tint: "#e8590c") }
        HStack(alignment: .top, spacing: 6) { IDChip(id: "F-12.AC5"); Text("A department without a call time shows the sheet's default.").font(.callout); Pill(text: "new", tint: "#2f9e44") }
        Text("Use cases").font(.headline)
        Text("UC-1  Set a call time for a department").font(.callout)
      }.frame(maxWidth: .infinity, alignment: .topLeading).id("E3").callout(3, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 6) {
        Text("Clarification markers").font(.headline)
        VStack(alignment: .leading, spacing: 4) {
          Text("[?] Does a department's time apply to its crew on night shoots too?").font(.callout)
          Text("Options: yes · no, nights keep the sheet's time").font(.caption).foregroundStyle(.secondary)
          TextField("Your answer", text: "")
          Button("Save answer")
        }.padding(8).border("#f08c00").cornerRadius(6)
      }.frame(width: 300).id("E4").callout(4, alignment: .topTrailing).ref("F-DEF-2.AC1")
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Comments · 2").font(.headline)
      Text("ben (stakeholder): Nights are the case that goes wrong today.").font(.caption)
      Text("definition-reviewer: AC5 overlaps F-12.AC3; confirm which wins.").font(.caption).foregroundStyle(.secondary)
    }.id("E5").callout(5, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("F-12.CR-2").font(.headline)
    Text("Revision of F-12 at 0.4.0").font(.caption)
    Text("Supersedes F-12.AC2").font(.caption)
    Divider()
    Text("Approval will make suspect").font(.caption).foregroundStyle(.secondary)
    HStack { IDChip(id: "SCR-12"); IDChip(id: "R-CAL-004") }
  }
  .padding(10).frame(width: 240).id("E6").callout(6, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Definition author · F-12.CR-2", "Terminal"], lines: ["⏺ [?] marker 1 waits for the product owner", "⏺ sio issues label 52 --set needs-clarification"])
}
```

**States.**

- state draft-in-progress: the agent is still drafting → the clause list is read-only with the agent's tab named; Approve… is disabled
- state waiting-on-you: markers exist → the markers pane is expanded and the header shows the count
- state changed-meanwhile: the draft changed since opening → a strip "Changed meanwhile" with Show changes (PAT-9)
- state read-only: the person is a contributing stakeholder → Approve… and Change request… are not shown; Comment… is

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Approve… | the Define gate for this item | primary and prominent; disabled with a reason on hover while a marker is unanswered, the check fails or the item is not at ready; opens the gate sheet (DLG-GATE-01) |
| Version switch | Current, Agent draft, Changes | Current shows the approved wording; Agent draft the proposed wording; Changes the two together with changed clauses marked |
| Clause list | goal, capabilities, acceptance criteria, use cases and personas of the item | each clause has an ID chip, a Comment… action and its marks: new, changed, supersedes |
| Clarification markers | the agent's open questions with their options and the clause concerned | an answer is typed or chosen and saved as a comment; the last answer returns the item to the agent |
| Comments | the issue's comments with author and role, and the reviewer's findings | read-only text; Comment… opens the composer (DLG-CMN-02); a stakeholder's comments never change state |
| Inspector | the item's kind, base version, what it supersedes, and the items approval will make suspect | read-only; each chip opens its item; the suspect list is the one shown in the gate sheet |

</div>

**Entry and exit.**

- entry: Return on a card of the board (SCR-DEF-01); an Inbox row (SCR-SHELL-06); a deep link `specitout://open?id=F-12`
- Change request… in the breadcrumb or Item menu opens DLG-DEF-02; Put on hold… and Withdraw… open DLG-DEF-03
- ⌘↩ opens the gate sheet on the item when Approve… is enabled (DLG-GATE-01)
- an ID chip opens the item in the Trace view (SCR-TRC-01) or here when it is a definition item
- Edit as change request… (V2) switches to the edit mode (SCR-DEF-03)

### SCR-DEF-03 Feature edit mode (edit as change request) { #scr-def-03 }

**Kind:** View · **Use cases:** [UC-DEF-06](#uc-def-06) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: Edit as change request… in the feature detail (SCR-DEF-02); the edit's difference becomes the body of a change request (UC-DEF-06)

### SCR-DEF-04 Ingest { #scr-def-04 }

**Kind:** View · **Use cases:** [UC-DEF-02](#uc-def-02), [UC-DEF-20](#uc-def-20), [UC-DEF-22](#uc-def-22) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: Ingest in the Define view; a source document dropped on the window opens it here (UC-DEF-02)

### SCR-DEF-05 Personas { #scr-def-05 }

**Kind:** View · **Use cases:** [UC-DEF-08](#uc-def-08) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: Personas in the Define view (UC-DEF-08)

### SCR-DEF-06 Roadmap and releases { #scr-def-06 }

**Kind:** View · **Use cases:** [UC-DEF-14](#uc-def-14), [UC-DEF-19](#uc-def-19) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: Roadmap in the Define view; order features and plan releases (UC-DEF-14, UC-DEF-19)

### SCR-DEF-07 Release readiness and go/no-go { #scr-def-07 }

**Kind:** View · **Use cases:** [UC-DEL-01](deliver.md#uc-del-01), [UC-DEL-02](deliver.md#uc-del-02), [UC-DEL-03](deliver.md#uc-del-03), [UC-DEL-06](deliver.md#uc-del-06), [UC-DEL-07](deliver.md#uc-del-07) · **Status:** draft

**Purpose.** Where the product owner checks that a release is ready, reads its notes and decides.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Release readiness — SpecItOut", id: "SCR-DEF-07", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Product Owner", selection: "  CallSheet-macOS", inbox: 3) content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Release candidate 1.3.0").font(.title2)
      Pill(text: "candidate", tint: "#868e96")
      Text("since v1.2.0").font(.caption).foregroundStyle(.secondary)
      Spacer()
      Button("Decide release…").buttonStyle(.borderedProminent).disabled(true).id("E1").callout(1, alignment: .top).ref("F-DEL-2.AC2")
    }
    SegmentedControl(items: ["Readiness", "Notes", "History"], selected: "Readiness")
    HStack(alignment: .top, spacing: 12) {
      VStack(alignment: .leading, spacing: 6) {
        Text("3 of 6 clean").font(.headline)
        List {
          Row("F-7 Location notes", subtitle: "accepted · review approved", detail: "clean")
          Row("F-8 Cast and crew roster", subtitle: "accepted · review waived by ben", detail: "clean")
          Row("F-9 Shoot day calendar", subtitle: "2 bugs open at high", detail: "blocks").selected()
          Row("F-10 Share a sheet by link", subtitle: "acceptance 3 of 5", detail: "blocks")
          Row("F-11 Crew contact list", subtitle: "suspect: F-11.AC2 changed", detail: "blocks")
          Row("Fixes: #52, #55", subtitle: "closed since v1.2.0", detail: "clean")
        }.id("E2").callout(2, alignment: .topTrailing)
      }.frame(maxWidth: .infinity, alignment: .topLeading)
      VStack(alignment: .leading, spacing: 6) {
        Text("Release notes (draft)").font(.headline)
        Text("Added: location notes, cast and crew roster. Fixed: sheet totals after a day is removed (#52).").font(.caption)
        Text("Drafted by release-scribe from 5 accepted work items.").font(.caption).foregroundStyle(.secondary)
        Button("Edit notes")
      }.frame(width: 300).padding(8).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing)
    }
    HStack(spacing: 8) {
      Text("Severity at or above").font(.caption)
      Picker("Severity", selection: "high") { Text("critical"); Text("high"); Text("medium") }.labelsHidden().pickerStyle(.menu)
      Spacer()
      Text("A recorded release cannot be changed; a mistake goes in the next release's notes.").font(.caption).foregroundStyle(.secondary)
    }.id("E4").callout(4, alignment: .topTrailing).ref("F-DEL-2.AC5")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Why F-9 blocks").font(.headline)
    HStack { IDChip(id: "F-9"); IDChip(id: "bug #58"); IDChip(id: "bug #59") }
    Text("Two bugs at high severity are open.").font(.caption)
    Button("Open F-9")
  }
  .padding(10).frame(width: 240).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Release scribe · 1.3.0", "Terminal"], lines: ["⏺ sio release check --since v1.2.0 --severity high", "  3 of 6 clean · 3 blockers", "⏺ drafting releases/draft-v1.3.0.md"])
}
```

**States.**

- state no-candidate: nothing is accepted since the last release → "Nothing to release" and the last release record
- state recorded: the candidate was decided Go → the view shows the release record with its tag, read-only; there is no edit
- state stale: the check failed to run → banner with the failed command and Retry (PAT-5)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Decide release… | the Release gate | primary; disabled while blockers remain, with a reason, unless the person has chosen Override and given one; opens the gate sheet (DLG-GATE-01) |
| Readiness list | each work item and fix since the last release with its check result from `sio release check` | rows are clean, warning or blocks; the header counts "3 of 6 clean"; a row opens its cause in the inspector |
| Release notes | the draft notes and their provenance | Edit notes opens the editor; the preview shows the notes as the release will record them |
| Severity and notice | the severity at or above which open bugs block | changing it recomputes the list; a fixed notice says a recorded release cannot be changed |
| Cause inspector | the selected row's cause: the bugs, reviews or suspects behind it | read-only; chips open the items |

</div>

**Entry and exit.**

- entry: Release in the view picker (⌘3); an Inbox row "Decide release 1.3.0"
- the tabs Readiness, Notes and History show the checks, the notes and the earlier release records
- New release candidate opens the candidate dialog listing accepted items to include (UC-DEL-06)
- Open on a blocker opens the item in its owning app (APP-7)

### SCR-DEF-08 Definition overview pages { #scr-def-08 }

**Kind:** View · **Use cases:** [UC-DEF-17](#uc-def-17), [UC-DEF-18](#uc-def-18) · **Status:** stub

**Purpose.** _To write._

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| _…_ | | |

</div>

**Entry and exit.**

- entry: Overview in the Define view; edit the purpose, product, users, concepts, principles, roadmap and glossary pages (UC-DEF-17, UC-DEF-18)

## UX requirements

### UXR-DEF-001 A board card's column is derived { #uxr-def-001 }

A board whose cards can be dragged lets people record what they wish were true. Here the column is evidence of work done.

| | Statement |
|---|---|
| C1 | A board card's column MUST be derived from the item's labels, queue entries and commits and MUST NOT be settable by dragging or by any control. |
| C2 | A drag of a card to another column MUST end with the card back in its column and a notice that states why. |
| C3 | Every state change a person can make (hold, withdraw, approve) MUST be made through the action that records it, never through the card's position. |
| V1 | Drag a card across columns: it returns, and the notice is shown; nothing is written (check the issue store for no new commit). |
| V2 | Change an item's label with `sio issues label` and see its card move within five seconds without a manual refresh. |

### UXR-DEF-002 An approved feature changes only by change request { #uxr-def-002 }

Approved wording is what design, specification and tests cite. Changing it silently makes those citations false.

| | Statement |
|---|---|
| C1 | The wording of an approved feature MUST change only through a change request that is approved and applied; the wording MUST be read-only in the feature detail after approval. |
| C2 | Editing an approved feature in place MUST offer to file a change request from the edit and MUST NOT write to the approved wording. |
| C3 | A revision MUST name the criteria it supersedes before it can be filed. |
| V1 | Open an approved feature; every clause has no edit control, and Edit as change request… files a request. |
| V2 | File a revision with no superseded criterion: the action is disabled and the checker refuses the same request from the command line. |
