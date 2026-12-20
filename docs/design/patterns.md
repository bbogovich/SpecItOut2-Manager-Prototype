# Patterns and state models

Interaction patterns every app follows, and the state models the apps derive from the issues, the queue and
the agent sessions. Status is derived, never set (UXR-GEN-004).

## Patterns

### PAT-1 Gate decision with evidence { #pat-1 }

One decision, one place, with its evidence (SRC-2 principle 5). The client does not bind approvals to a hash yet; the app records and compares it (UXQ-1).

| | Statement |
|---|---|
| R1 | A gate is decided only in the gate sheet (DLG-GATE-01), opened by a person from the inbox, an item's primary action or ⌘↩; never from an agent's terminal. |
| R2 | The sheet shows the evidence the gate needs (the item, its diff or report, the checks that ran) and what deciding it changes (suspects raised, issues pushed, versions bumped). |
| R3 | The primary action is disabled until the evidence exists; its help says what is missing. |
| R4 | Approve, Request changes (with a comment, sets feedback-provided) and Reject (with a reason, closes not_planned) are the outcomes; the acting role and the person's alias are recorded. |
| R5 | The sheet records the content hash it showed; if the item changed before the decision is written, the decision is refused and the sheet shows what changed. |
| R6 | Consecutive gates waiting on the same person may be decided in one sheet as numbered steps (gate chaining); each still writes its own record. |
| X1 | Approving feature F-12: evidence = the drafted feature, the reviewer's findings (none open), no clarification markers left; consequence = applied with `sio change apply`, design issues filed by `sio handoff`. |

### PAT-2 Agent work in the open { #pat-2 }

Agents work where the person can see them, in the project's own terminal, with the plugin's rules.

| | Statement |
|---|---|
| R1 | Every action that asks an agent to work (Draft, Review, Implement, Run audit, Prompt about this) starts or reuses a session in the agent dock (DLG-SESS-01) and shows it; nothing runs hidden. |
| R2 | The work is handed over as a prompt file in the project and a one-line instruction pointing at it; the app never types a conversation into a session. |
| R3 | An item's state changes only when the agent's commands change it (a label, a queue entry, a commit); the app shows the change when it happens, never before. |
| R4 | While an agent works on an item, the item shows a working badge with the session; clicking it shows the session. |
| R5 | An agent waiting for the person turns its dot amber and flashing in every app's sidebar and dock, and adds a row to the inbox. |
| X1 | Implement #41 → BuildItOut enqueues #41, starts an implementer session in the project folder, and the dock shows it working; #41 moves to in-progress when the session runs `sio issues start`. |

### PAT-3 Change by editing, review by comparing { #pat-3 }



| | Statement |
|---|---|
| R1 | A change to an approved item starts by editing a draft of it (sio-docs draft); the draft's diff becomes the change request's body. |
| R2 | Every proposed change is reviewed as a compare: side by side, overlaid, or as a diff; three-way when its base moved. |
| R3 | The kind of change is chosen when it is filed: additive, revision (naming what it supersedes), correction, clarification or editorial. |
| R4 | A draft belongs to one writer at a time; a draft another session holds is shown locked with its owner. |
| X1 | Revise SCR-DEF-02 in MockItOut → a draft; Submit → a design issue whose body is the compare. |

### PAT-4 IDs as chips { #pat-4 }



| | Statement |
|---|---|
| R1 | Every ID shown anywhere is a chip coloured by layer: features and criteria green, design items purple, requirements and architecture blue, issues amber, tests teal, bugs red, releases gray. |
| R2 | Click opens the item's trace in the inspector; ⌘-click opens the item in its owning app (APP-7); right-click offers Copy ID, Copy citation ([Name:]ID[.label][@version]), Copy link, Open on site, Open in editor. |
| R3 | Colour is never the only signal: the ID's prefix says the layer. |
| R4 | Dragging a chip into a text field inserts its citation. |
| X1 | F-12.AC4, UC-DEF-05, R-CAL-004.C3@1.4.0, #41, TC-2. |

### PAT-5 Command failure and recovery { #pat-5 }



| | Statement |
|---|---|
| R1 | A failed plugin command is shown where it was needed: an inline banner naming the command in the client's own words, with Retry and Show log. |
| R2 | A failure that comes from setup (a client missing, a plugin not enabled, a token missing) offers Fix setup, which opens the setup checklist on that line (SCR-SET-01). |
| R3 | A write refused because another session holds the item (a queue lock or a draft) says who holds it and offers to wait or open that session. |
| R4 | Output that is not the expected JSON is treated as a failure and shown raw in the log, never guessed at. |
| R5 | Nothing is retried silently more than once; a second failure stays on screen until the person acts. |
| X1 | "vio issues label 41 --set ready failed: issue #41 is held by run 20261219-…; held by the implementer session in BuildItOut" · Wait · Open session. |

### PAT-6 Annotation to issue or prompt { #pat-6 }



| | Statement |
|---|---|
| R1 | In a documentation site, a person selects text or picks a block; the annotation keeps the page, the source file and line, the heading path and the quoted text with a little context on each side. |
| R2 | Annotations stay drafts on this machine until filed; filing turns them into an issue, a clarification, a page note or a prompt, carrying the anchor (`--anchor-json`). |
| R3 | A prompt sends the annotations to an agent session, which writes a draft of the changed pages; the person reviews the draft as a compare and accepts it (a change issue is filed), revises it or discards it. |
| R4 | When the page changes, an annotation is found again by its quoted text; if it moved it follows, if it changed it is marked stale, if it vanished it is marked orphaned. |
| X1 | Spec Maintainer selects "within five seconds" in R-CAL-004 → Clarification → an issue on CallSheet-Spec citing R-CAL-004.C3 with the quote. |

### PAT-7 Sittings and re-entry notes { #pat-7 }



| | Statement |
|---|---|
| R1 | Opening a workspace after a break shows the last re-entry note first: where things stand, what is next, open questions, and what agents did since. |
| R2 | End Sitting (⇧⌘E) offers a note drafted by an agent from the sitting's activity, for the person to edit, and offers to capture findings to the vault. |
| R3 | The note is kept locally per workspace; it is never committed to a project. |

### PAT-8 Hand-off to a sibling app { #pat-8 }



| | Statement |
|---|---|
| R1 | An action owned by another app reads "Open in <App>"; it opens that app on the item (APP-7) and the current app shows the item as "being worked on in <App>". |
| R2 | When the other app's work changes the project (a draft, a label, a commit), the first app refreshes the item; nothing is passed back except through the project. |
| R3 | Back (⌘[) in the other app returns to the item in the first app. |
| R4 | The hand-off never requires both apps to stay open: the project is the only channel. |
| X1 | SpecItOut feature F-12 → Open design in MockItOut → designer submits → SpecItOut shows the new design issue under F-12. |

### PAT-9 Freshness and changed-meanwhile { #pat-9 }



| | Statement |
|---|---|
| R1 | The apps watch each project's .specitout folder, the issues branch, the docs worktree and the git refs, and re-read only what changed; ⌘R re-reads everything. |
| R2 | A view knows the version it shows; when the item changes underneath, a "Changed meanwhile" strip offers Show changes and Reload. |
| R3 | An edit in progress over a changed item offers Compare, Keep mine and Discard mine; a stale write is refused by the client and shown with PAT-5. |
| R4 | No locks are taken by the apps; the clients' own locks are respected and shown. |

## State models

### ST-1 Work item (derived) { #st-1 }



| | Statement |
|---|---|
| S1 | state Proposed: a feature or change request issue at triage, needs-clarification or ready on the definition |
| S2 | state Defined: the definition change is applied |
| S3 | state Designing: design issues for it are open |
| S4 | state Specifying: specification issues for it are open |
| S5 | state Implementing: implementation issues for it are open or in the queue |
| S6 | state Verifying: its verification items are open |
| S7 | state Accepted: every acceptance item passed or was waived and the PO accepted it |
| S8 | state Delivered: it is in a release recorded as go |
| S9 | state Withdrawn: its issue closed not_planned |
| T1 | S1 → S2 — the definition change set is applied (sio change apply) |
| T2 | S2 → S3 — sio handoff files design issues (only when it has a UI) |
| T3 | S2 → S4, S3 → S4 — the design is applied, or it has none; requirements are pushed |
| T4 | S4 → S5 — spec-ready; implementation issues are cut |
| T5 | S5 → S6 — every implementation issue is verified |
| T6 | S6 → S5 — a bug is filed against it |
| T7 | S6 → S7 — the PO accepts the work item |
| T8 | S7 → S8 — a release containing it is recorded go |
| T9 | S1 → S9, S5 → S9 — withdrawn |
| V1 | Overlays, not states: blocked, suspect, on hold, split by target, bug count; a card shows them as badges. |
| V2 | The state is computed from issues and versions every time; no app stores it or lets a person set it. |

### ST-2 Document-tier issue labels { #st-2 }

Definition, design and specification issues, as the plugins name them (UXD-5).

| | Statement |
|---|---|
| S1 | state triage: filed, not yet reviewed |
| S2 | state needs-clarification: a person must answer a question |
| S3 | state feedback-provided: answered; the agent revises |
| S4 | state ready: wording proposed, awaiting the gate |
| S5 | state approved: a person approved it |
| S6 | state applied: change records written, version released |
| S7 | state blocked, deferred: waiting on something else, or put aside |
| T1 | S1 → S4 — the reviewing agent proposes wording (an agent may file a complete issue straight at ready) |
| T2 | S1 → S2, S4 → S2 — a question is parked |
| T3 | S2 → S3 → S4 — answered, revised |
| T4 | S4 → S5 — a person approves in the gate sheet (DLG-GATE-01); never an agent |
| T5 | S5 → S6 — sio change apply; the issue closes completed |
| V1 | Exactly one lifecycle label at a time (the client enforces it); approved is never set at creation. |

### ST-3 Implementation issue labels (SpecItOut projects) { #st-3 }



| | Statement |
|---|---|
| S1 | state ready: cut by decomposition with its spec references |
| S2 | state in-progress: an implementer session holds it |
| S3 | state implemented: code committed, tests pass |
| S4 | state in-review: the work item's review is open |
| S5 | state approved: the reviewer approved the reviewed tree |
| S6 | state verified: merged and verified by sdd-verify |
| S7 | state closed: the developer signed off (completed) |
| S8 | state triage, diagnosed, spec-gap: a bug before it is ready; spec-gap waits on an upstream correction |
| S9 | state needs-clarification, feedback-provided, blocked, spec-drift |
| T1 | S1 → S2 → S3 → S4 — the queue runs it |
| T2 | S4 → S5 — a person approves the review; never an agent |
| T3 | S5 → S6 → S7 — merged, verified, signed off |
| T4 | S8 → S1 — a bug diagnosed with spec references and an analysis comment |
| V1 | BuildItOut shows these; SpecItOut shows them read-only in trace. |

### ST-4 Prototype issue labels { #st-4 }



| | Statement |
|---|---|
| S1 | state triage, ready: filed; an agent files complete issues at ready |
| S2 | state in-progress: the runner holds it |
| S3 | state needs-clarification: parked with a question; its dependents wait as blocked |
| S4 | state feedback-provided: answered; re-queued |
| S5 | state done: the queue entry finished done, the issue closed completed, commits carry Issue:, Docs: and Spec-Ref: trailers |
| T1 | S1 → S2 — vio run next hands it to a fresh implementer |
| T2 | S2 → S5 — the floors hold (tests, vio-docs check, vio commit) |
| T3 | S2 → S3 — the implementer cannot decide; it comments and finishes the entry failed |
| T4 | S3 → S4 → S1 — vibe-answer records the answer and re-enqueues it |
| V1 | No approved, in-review, implemented or verified in a prototype; nothing asks a person to approve. |

### ST-5 Queue entries { #st-5 }



| | Statement |
|---|---|
| S1 | state planned: queued with --plan; holds the issue against a second trigger, locks nothing |
| S2 | state waiting: dispatched to a run |
| S3 | state in-progress: the run started it; the issue is locked to that run |
| S4 | state done, failed, cancelled: finished |
| T1 | S1 → S2 — dispatch (SpecItOut projects) or vio run next (prototypes) |
| T2 | S2 → S3 — the session runs issues start --run |
| T3 | S3 → S4 — issues finish --run --result done&#124;failed, or cancel |
| V1 | An active entry whose run's process is gone is shown stale, never as working; recovery is issues resume. |

### ST-6 Agent session { #st-6 }



| | Statement |
|---|---|
| S1 | state trust pending: the folder-trust prompt is open in the terminal; the app waits for the person |
| S2 | state starting: the agent CLI is launching in the project folder |
| S3 | state working: a prompt or tool call is running (hooks: prompt submitted, tool use) |
| S4 | state waiting for you: the agent asks for permission or input (hooks: notification of a permission prompt or question) |
| S5 | state idle: the agent finished its turn (hooks: stop) |
| S6 | state failed: the process ended with an error, or a stall passed ten minutes without output |
| S7 | state ended: the process ended normally |
| T1 | S1 → S2 — the person answered the trust prompt in the terminal |
| T2 | S2 → S3 → S5 — normal work |
| T3 | S3 → S4 → S3 — the person answers in the terminal |
| T4 | any → S6, S7 — the process ends |
| V1 | Hooks are the source of the state; reading the terminal output is only a fallback and is shown as estimated. |
| V2 | Dots: working green, waiting for you amber and flashing, idle gray, failed red, ended none. |

### ST-7 VibeItOut run { #st-7 }



| | Statement |
|---|---|
| S1 | state stopped: nothing runs |
| S2 | state playing: vio run next hands planned entries to fresh implementer sessions |
| S3 | state pausing: the current issue finishes; no new one starts |
| S4 | state interrupted: the run ended without finishing an entry; recovery needed |
| S5 | state frozen: graduated; never plays again |
| T1 | S1 → S2 — Play (vio run play; --allow-red to run features while the code is red) |
| T2 | S2 → S3 → S1 — Pause, then the current issue finishes |
| T3 | S2 → S1 — Stop |
| T4 | S2 → S4 — the runner's process died; Resume inspects both worktrees |
| T5 | S1 → S5 — vio graduate --freeze |
| V1 | While the code status is red, playing holds back features (held_by_health) unless allowed. |

### ST-8 Annotation { #st-8 }



| | Statement |
|---|---|
| S1 | state draft: on this machine only |
| S2 | state filed: became an issue, clarification or page note (the issue carries the anchor) |
| S3 | state prompted: sent to an agent; a draft is being written or waits for review |
| S4 | state resolved: the issue closed, or the draft was accepted or discarded |
| S5 | state stale: its quoted text changed |
| S6 | state orphaned: its quoted text is gone |
| T1 | S1 → S2 — File; S1 → S3 — Ask an agent |
| T2 | S3 → S4 — Accept or Discard the draft |
| T3 | S1 → S5, S1 → S6 — the page changed underneath |
| T4 | S5 → S1 — the person re-anchors it |
