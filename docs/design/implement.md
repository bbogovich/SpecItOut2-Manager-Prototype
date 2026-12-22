# Implement and supervise agents

**App:** BuildItOut · **Stage:** Implement · **Personas:** 

## Use cases

### UC-IMPL-01 Decompose intake into implementation issues { #uc-impl-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | queue-analyst agent | — | [SCR-IMPL-01](#scr-impl-01) | — |

**Serves.** [F-IMPL-1](../definition/features/implement.md#f-impl-1-queue-by-work-item-and-one-clean-session-per-issue)

**Goal.** Accept the pushed work item and have the queue-analyst agent file a batch of implementation issues in prerequisite order.

**Preconditions.** _To write._

**Trigger.** The person clicks Decompose on a work item that is spec-ready and has no implementation issues (SCR-IMPL-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-02 Accept a batch { #uc-impl-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | queue-analyst agent, PER-ARC | — | [SCR-IMPL-01](#scr-impl-01), [DLG-IMPL-01](#dlg-impl-01), [SCR-IMPL-02](#scr-impl-02) | [FL-IMPL-01](#fl-impl-01) |

**Serves.** [F-IMPL-1](../definition/features/implement.md#f-impl-1-queue-by-work-item-and-one-clean-session-per-issue) · **Satisfies.** F-IMPL-1.AC3, F-IMPL-1.AC4

**Goal.** Accept the batch of issues the queue-analyst agent filed for a work item, once the agent states that no question is open, so that every issue is planned in the queue.

**Preconditions.**

1. The queue-analyst agent has run sdd-decompose for a work item; its issues exist at ready and carry spec references and an analysis.
2. The person acts as Developer and the issues are not yet planned.

**Trigger.** The person clicks Accept batch… on a work item that shows a batch band in the queue (SCR-IMPL-01), or opens the matching inbox row (SCR-SHELL-06).

**Main success scenario.**

1. The queue shows the work item with a band 'Batch of 6 issues filed by queue-analyst, not accepted' above its issues in dependency order (SCR-IMPL-01).
2. The sheet lists each issue with its requirement, priority, dependencies and wave, and quotes the agent's statement of open questions (DLG-IMPL-01).
3. The person may open an issue from the list to read it (SCR-IMPL-02), or untick an issue to leave it out of this acceptance.
4. When the statement says no question is open, the person clicks Accept batch (DLG-IMPL-01).
5. The app plans each ticked issue in dependency order and adds a comment to each naming who accepted and in which role.
6. The sheet closes; every accepted issue shows a planned entry and Run as its next action (SCR-IMPL-01).

**Alternatives and exceptions.**

- **2a** the statement lists an open question → Accept batch is disabled and its hover text names the question; the person answers it (UC-IMPL-04) or asks the agent to revise the batch.
- **5a** an issue is no longer at ready, or already holds an entry → it is skipped and listed with the reason; the others are planned.
- **5b** a command fails → a banner names the failed command with Retry and Show log (PAT-5); the entries planned so far stay and are shown.

**Postconditions and record.** One planned queue entry per accepted issue and one comment per issue 'Batch accepted by human:<alias> as Developer'. No label changes; the issues stay at ready.

**Gate.** Accepting a batch is the developer's confirmation, not an approval of the issues; no `approved` label is set (F-IMPL-1.N2, UXQ-1).

**Without the app.** `sio issues list --label ready`, then `sio issues enqueue --action implement --plan <id>…` in the order `sio plan` gives, and `sio issues comment <id> --actor human:<alias>`; `sio issues queue` shows the result.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-03 Run an agent session on an issue { #uc-impl-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | implementer agent, tester agent, challenger agent | — | [SCR-IMPL-01](#scr-impl-01), [DLG-SESS-01](sessions.md#dlg-sess-01), [SCR-SESS-01](sessions.md#scr-sess-01), [SCR-SESS-02](sessions.md#scr-sess-02), [SCR-IMPL-02](#scr-impl-02) | [FL-IMPL-01](#fl-impl-01) |

**Serves.** [F-IMPL-1](../definition/features/implement.md#f-impl-1-queue-by-work-item-and-one-clean-session-per-issue) · **Satisfies.** F-IMPL-1.AC2, F-IMPL-1.AC5, F-IMPL-1.AC6, F-IMPL-1.AC7

**Goal.** Have an agent implement one issue in a session of its own: tests first, then the code, then the documents, ending at in-review.

**Preconditions.**

1. The issue is at ready (a bug may be at diagnosed), its dependencies are finished and it has a planned queue entry.
2. The project folder is trusted by the CLI session (hasTrustDialogAccepted) or the person will answer the trust prompt in the terminal.

**Trigger.** The person clicks Run next on a work item, Run on an issue row, or Start queue (SCR-IMPL-01).

**Main success scenario.**

1. The queue shows the next action for the issue and the work item it belongs to (SCR-IMPL-01).
2. The app re-checks the gate of the entry: label, dependencies and that no other run holds the issue.
3. The Start agent session sheet opens with the task 'Implement #41', the project folder as working directory, the implementer agent and its model (DLG-SESS-01).
4. The person clicks Start; the app dispatches the entry, receives a run id, and starts a new session in the project folder with the issue and run id as its hand-off.
5. The session opens as a tab in the agent dock and as a row in Sessions; the agent marks the entry in-progress (SCR-SESS-01, SCR-SESS-02).
6. The agent writes failing tests, implements, makes the tests pass, updates the documents and the ledger, and has the challenger check the change.
7. The agent finishes the entry as done with the outcome in-review; the issue row shows its new label, the hand-off evidence and the cost so far (SCR-IMPL-01, SCR-IMPL-02).
8. The inbox gains a review for the work item once every issue of it is at in-review (SCR-SHELL-06).

**Alternatives and exceptions.**

- **2a** a dependency is unfinished or the label does not allow the action → Run is disabled and the hover names the dependency or label.
- **4a** the folder is not trusted → the session starts and the sheet shows 'Claude is waiting for you to answer the trust prompt in the terminal'; no prompt text is sent until the person answers it.
- **6a** the agent parks a question → the issue goes to needs-clarification, the entry finishes failed with reason clarification, and the row turns amber (UC-IMPL-04).
- **6b** the session ends or fails without finishing the entry → the entry is shown as stale or failed with Resume and Open session; nothing is retried automatically (UC-IMPL-05).
- **7a** the challenger finds a problem the agent cannot fix → the entry finishes failed and the issue stays at in-progress with the findings in a comment.

**Postconditions and record.** A queue entry that passed planned, waiting, in-progress to done; the issue at in-review or implemented; commits that carry the issue trailer; cost records for the session.

**Gate.** The agent never approves; the issue waits for the review gate of the work item (UC-REV-06). Starting one issue never reuses another's session (UXR-IMPL-001).

**Without the app.** `sio issues dispatch <id>`, then in the project folder `claude` running the sdd-implement skill with the issue and run ids from the hand-off; the agent calls `sio issues start|finish`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-04 Answer a clarification question { #uc-impl-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | implementer agent, issue-reviewer agent | — | [SCR-IMPL-01](#scr-impl-01), [DLG-IMPL-02](#dlg-impl-02), [SCR-SESS-02](sessions.md#scr-sess-02) | [FL-IMPL-01](#fl-impl-01) |

**Serves.** [F-IMPL-2](../definition/features/implement.md#f-impl-2-supervise-agent-sessions-and-answer-their-questions) · **Satisfies.** F-IMPL-2.AC2, F-IMPL-2.AC3

**Goal.** Answer a question an agent parked on an issue so that the issue returns to review and then to the queue.

**Preconditions.**

1. An issue is at needs-clarification and its queue entry has finished failed with reason clarification.

**Trigger.** The person clicks an amber Answer… on the issue's row in the queue (SCR-IMPL-01), opens the matching inbox row (SCR-SHELL-06), or answers from the waiting session (SCR-SESS-02).

**Main success scenario.**

1. The sheet opens (DLG-IMPL-02) with the agent's question, the requirements it cites as chips, and the issue's body.
2. The person writes the answer; Send answer is enabled when the text is not empty.
3. The person clicks Send answer; the app adds the answer as a comment under the person's alias and role.
4. The app sets the label feedback-provided.
5. The sheet closes; the row shows 'Review next' with a button that starts the issue-reviewer agent (sdd-review-issues) through the start sheet (DLG-SESS-01).
6. The issue-reviewer returns the issue to ready; the person then plans it again (UC-IMPL-02 or the row's Plan action).

**Alternatives and exceptions.**

- **3a** the issue is no longer at needs-clarification, or a newer answer exists → the sheet shows what changed and the answer in place; the person decides whether to send (PAT-9).
- **1a** the question came from a delegated run, not an issue → the answer goes to the run (UC-IMPL-12).
- **3b** the command fails → PAT-5 banner; the typed answer is kept.

**Postconditions and record.** A comment 'human:<alias>, Developer' with the answer and the label feedback-provided; the entry history shows the failed entry and, later, the new planned entry.

**Gate.** Answering is a human act; an agent's comment never clears the label.

**Without the app.** `sio issues comment <id> --body-file answer.md --actor human:<alias>`, `sio issues label <id> --set feedback-provided`, then sdd-review-issues, then `sio issues enqueue --action implement --plan <id>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-05 Supervise running and delegated sessions { #uc-impl-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | delegates | — | [SCR-SESS-02](sessions.md#scr-sess-02), [SCR-SESS-01](sessions.md#scr-sess-01), [DLG-SESS-01](sessions.md#dlg-sess-01) | — |

**Serves.** [F-IMPL-2](../definition/features/implement.md#f-impl-2-supervise-agent-sessions-and-answer-their-questions) · **Satisfies.** F-IMPL-2.AC1, F-IMPL-2.AC4, F-IMPL-2.AC5, F-IMPL-2.AC6

**Goal.** See the state of every agent session and delegated run working on the project and act on the ones that need the person.

**Preconditions.**

1. At least one agent session or delegated run exists, or the queue has active entries.

**Trigger.** The person opens Sessions (⌘2), clicks an amber or red dot in the sidebar's Agents section, or opens the dock (⌃`).

**Main success scenario.**

1. Sessions lists each running session and delegated run with its issue chip, task, state dot, age and queue entry state; waiting and failed ones come first (SCR-SESS-02).
2. The person selects a row; the detail shows the task, the issue, the last lines of the session, the queue entry and the cost so far (SCR-SESS-02).
3. The person clicks Attach; the session opens as a tab in the dock where the person can read it and answer in the terminal (SCR-SESS-01).
4. For a delegated run at needs-input the person writes the answer in the row's detail; the app writes it to the run and the run resumes (UC-IMPL-12).
5. For a stale entry, whose run's process is gone, the row offers Resume; the person starts a new session on the issue (UC-IMPL-03).
6. The person clicks Stop on a running session and confirms; the app cancels its queue entry with the reason 'stopped by person'.

**Alternatives and exceptions.**

- **1a** nothing runs → 'No agents running'; the next actions from the queue are listed (UC-IMPL-11).
- **1b** no delegation is configured → the delegated-runs group is not shown.
- **6a** the session may have uncommitted changes in the worktree → the confirmation says so and offers Open worktree; the entry is cancelled only after confirmation.
- **3a** the session waits at a permission prompt → the prompt stays visible in the terminal; the app sends no keystroke to answer it.

**Postconditions and record.** Cancelled and resumed entries are recorded with the actor and reason; answered delegated runs have the answer file written.

**Gate.** Run control changes the queue's entries only; it never changes an issue's label.

**Without the app.** `sio issues queue --state active`, `sio-delegate runs`, `sio issues resume`, `sio issues cancel --run <run> --reason …`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-06 Inspect an issue { #uc-impl-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-IMPL-02](#scr-impl-02) | — |

**Serves.** [F-IMPL-3](../definition/features/implement.md#f-impl-3-inspect-an-issue-trace-evidence-and-cost) · **Satisfies.** F-IMPL-3.AC1, F-IMPL-3.AC2, F-IMPL-3.AC3

**Goal.** Read an issue's trace, the hand-off evidence (tests failing then passing, documents commit, rescan) and its cost.

**Preconditions.** _To write._

**Trigger.** The person opens an issue from the queue, a chip or the inbox (SCR-IMPL-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-07 Find pending ledger work { #uc-impl-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-IMPL-04](#scr-impl-04) | — |

**Serves.** [F-IMPL-4](../definition/features/implement.md#f-impl-4-keep-the-ledger-upstream-changes-and-forge-in-step) · **Satisfies.** F-IMPL-4.AC1

**Goal.** See requirements implemented at an older version and the clauses to apply.

**Preconditions.** _To write._

**Trigger.** The person opens Ledger and filters to pending work (SCR-IMPL-04).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-08 Reconcile after an upstream change { #uc-impl-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-IMPL-05](#scr-impl-05) | — |

**Serves.** [F-IMPL-4](../definition/features/implement.md#f-impl-4-keep-the-ledger-upstream-changes-and-forge-in-step) · **Satisfies.** F-IMPL-4.AC2

**Goal.** When a tier moved, see the hand-offs and suspects and run reconciliation after a dry run.

**Preconditions.** _To write._

**Trigger.** An upstream version is newer than the project's pin (SCR-IMPL-05).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-09 Resolve forge sync conflicts { #uc-impl-09 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | issue-sync-resolver agent | — | [SCR-IMPL-06](#scr-impl-06) | — |

**Serves.** [F-IMPL-4](../definition/features/implement.md#f-impl-4-keep-the-ledger-upstream-changes-and-forge-in-step) · **Satisfies.** F-IMPL-4.AC3

**Goal.** See where the forge and the issues branch disagree and settle each case.

**Preconditions.** _To write._

**Trigger.** The sync status reports conflicted issues (SCR-IMPL-06).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-10 Add a task issue to a batch { #uc-impl-10 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-IMPL-01](#scr-impl-01) | — |

**Serves.** [F-IMPL-1](../definition/features/implement.md#f-impl-1-queue-by-work-item-and-one-clean-session-per-issue)

**Goal.** Add work the specification does not make obvious; each task cites the work item and a requirement or decision.

**Preconditions.** _To write._

**Trigger.** The person clicks Add task on a work item in the queue (SCR-IMPL-01).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-11 Triage issues and see what to do next { #uc-impl-11 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | issue-reviewer agent, queue-analyst agent | — | [SCR-IMPL-01](#scr-impl-01), [DLG-SESS-01](sessions.md#dlg-sess-01) | — |

**Serves.** [F-IMPL-1](../definition/features/implement.md#f-impl-1-queue-by-work-item-and-one-clean-session-per-issue) · **Satisfies.** F-IMPL-1.AC1, F-IMPL-1.AC2

**Goal.** Review issues at triage or feedback-provided, and see for each work item the recorded order of the rest: priority, dependencies and waves, with the one next action.

**Preconditions.**

1. The project has implementation issues.

**Trigger.** The person opens BuildItOut; the queue is the Developer's home view (⌘1), or clicks Queue in the view picker.

**Main success scenario.**

1. The queue groups issues by work item; each group header counts its issues by label and shows its next action (SCR-IMPL-01).
2. Issues at triage or feedback-provided appear first in each group under 'Needs review'.
3. The person clicks Triage on a group; the start sheet opens for the issue-reviewer agent (sdd-review-issues) over those issues (DLG-SESS-01).
4. When the agent finishes, each reviewed issue shows the label it set: ready, needs-clarification, diagnosed or spec-gap, with its analysis comment.
5. The remaining issues are shown in dependency order with priority and wave from the plan; each row shows its next action: Accept batch, Run, Review, Answer, or Wait for #n (SCR-IMPL-01).
6. The person selects the highlighted next action and takes it (UC-IMPL-02, UC-IMPL-03, UC-IMPL-04, UC-REV-01).

**Alternatives and exceptions.**

- **1a** no implementation issues → 'Nothing to implement'; work items that are spec-ready appear with Decompose (UC-IMPL-01).
- **5a** the plan cannot be read → the order falls back to priority then issue number, with a banner naming the failed command (PAT-5).
- **5b** the dependencies contain a cycle → the issues in it are flagged and no run is offered for them.

**Postconditions and record.** Nothing is written by reading; triage writes the labels and comments the issue-reviewer sets, under the agent's actor.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio issues list --label triage`, `--label feedback-provided`, `sio plan`, `sio issues queue`; the sdd-review-issues skill in an agent session.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-12 Answer a delegated run's question { #uc-impl-12 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | delegate | — | [SCR-SESS-02](sessions.md#scr-sess-02) | — |

**Serves.** [F-IMPL-2](../definition/features/implement.md#f-impl-2-supervise-agent-sessions-and-answer-their-questions) · **Satisfies.** F-IMPL-2.AC4

**Goal.** Answer a delegated run stopped at needs-input, in its terminal or in the app, and resume it.

**Preconditions.** _To write._

**Trigger.** A delegated run shows needs-input in Sessions (SCR-SESS-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-13 Implement or edit an issue by hand { #uc-impl-13 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | challenger agent, implementer agent | — | [SCR-IMPL-02](#scr-impl-02) | — |

**Serves.** [F-IMPL-3](../definition/features/implement.md#f-impl-3-inspect-an-issue-trace-evidence-and-cost) · **Satisfies.** F-IMPL-3.AC4

**Goal.** Edit by hand; the agent re-runs the tests and documents and the challenger still checks the change.

**Preconditions.** _To write._

**Trigger.** The person opens the issue's worktree from the issue (SCR-IMPL-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-IMPL-14 Sign off a verified issue { #uc-impl-14 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-IMPL-01](#scr-impl-01), [SCR-IMPL-02](#scr-impl-02), [DLG-CMN-03](dialogs.md#dlg-cmn-03) | — |

**Serves.** [F-IMPL-1](../definition/features/implement.md#f-impl-1-queue-by-work-item-and-one-clean-session-per-issue)

**Goal.** Close an issue that the verifier has marked verified, so the work item's implementation is complete.

**Preconditions.**

1. The issue is labelled verified; its change is merged and its verification items passed.

**Trigger.** The developer selects a verified issue in the Queue view (SCR-IMPL-01) — the row's next action reads Close as completed — or opens it (SCR-IMPL-02).

**Main success scenario.**

1. The inspector shows the evidence: the merge commit, the verification result, the ledger rows for its requirements and the cost.
2. The developer clicks Close as completed, or Close verified as completed… on the work item to close all its verified issues; a confirmation names the issue and what closing it changes (DLG-CMN-03).
3. The developer confirms; the issue closes as completed and the row leaves the queue.

**Alternatives and exceptions.**

- **1a** a ledger row for one of its requirements is missing → Close as completed is disabled with "R-CAL-006 has no ledger row" and a Show ledger link.
- **3a** the close fails → the problem sheet names the command (DLG-CMN-04).

**Postconditions and record.** The issue is closed completed with `--actor human:<alias>`; when every issue of the work item is closed, the work item moves to Verifying on SpecItOut's board (ST-1).

**Gate.** The developer's sign-off; agents never close a verified issue.

**Without the app.** `sio issues close <n> --reason completed --actor human:<alias>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-IMPL-01 An issue through the queue { #fl-impl-01 }

Use case [UC-IMPL-02](#uc-impl-02), [UC-IMPL-03](#uc-impl-03), [UC-IMPL-04](#uc-impl-04), [UC-REV-06](review.md#uc-rev-06) · screens [SCR-IMPL-01](#scr-impl-01), [DLG-IMPL-01](#dlg-impl-01), [SCR-IMPL-02](#scr-impl-02), [DLG-SESS-01](sessions.md#dlg-sess-01), [SCR-SESS-01](sessions.md#scr-sess-01), [SCR-SESS-02](sessions.md#scr-sess-02), [DLG-IMPL-02](#dlg-impl-02), [SCR-REV-01](review.md#scr-rev-01), [DLG-GATE-01](dialogs.md#dlg-gate-01), [DLG-REV-01](review.md#dlg-rev-01)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Issue at ready"])
  N2["Accept batch; planned queue entry"]
  N3["Dispatch and start a clean session"]
  N4["Failing tests first"]:::agent
  N5["Implement, update documents, challenger checks"]:::agent
  N6{"Needs clarification?"}
  N7["Person answers the question"]
  N8["issue-reviewer returns the issue to ready"]:::agent
  N9["Entry done; issue at in-review"]
  N10[["Approve the work-item review"]]:::gate
  N11["sdd-verify merges; issue verified"]:::agent
  N12["Developer closes the issue as completed"]
  N13(["Issue closed"]):::done
  N1 --> N2
  N2 --> N3
  N3 --> N4
  N4 --> N5
  N5 --> N6
  N6 -- "yes" --> N7
  N6 -- "no" --> N9
  N7 --> N8
  N8 --> N3
  N9 --> N10
  N10 --> N11
  N11 --> N12
  N12 --> N13
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** The path of one issue from ready to closed, with the one loop for a question.

## Screens and dialogs

### DLG-IMPL-01 Accept batch { #dlg-impl-01 }

**Kind:** Sheet · **Use cases:** [UC-IMPL-02](#uc-impl-02) · **Status:** draft

**Purpose.** The developer reads the batch once and plans it.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Accept batch — BuildItOut", id: "DLG-IMPL-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Accept batch for F-12").font(.headline)
  Text("Planning these issues puts them in the queue. It does not approve them.").font(.caption).foregroundStyle(.secondary)
  VStack(alignment: .leading, spacing: 6) {
    Checkbox("#40 Add call-time model · R-CAL-004 · high · wave 1", isOn: true)
    Checkbox("#41 Add call-time grid · R-CAL-004, R-CAL-006 · high · wave 2 · after #40", isOn: true)
    Checkbox("#57 Departments without a call time · R-CAL-007 · medium · wave 2", isOn: true)
    Checkbox("#58 Export the call sheet to PDF · R-CAL-010 · medium · wave 3 · after #41", isOn: true)
  }.id("E1").callout(1, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Text("queue-analyst: open questions").font(.subheadline)
    Text("None. All four issues cite their requirements, and the dependencies form a chain without a cycle.").font(.callout)
  }.padding(8).border(.separator).cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
  HStack {
    Spacer()
    Button("Cancel")
    Button("Accept batch").buttonStyle(.borderedProminent).id("E3").callout(3, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

**States.**

- state open-question: the statement lists a question → Accept batch is disabled; the hover quotes the question
- state partial: some issues cannot be planned → they are listed with reasons after the others were planned

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Batch issues | the issues of the batch with requirement, priority, dependencies and wave | each can be ticked or unticked; an issue's title opens its detail |
| Agent statement | the queue-analyst agent's statement of open questions | quoted; when it lists a question the primary button is disabled |
| Accept batch | the primary button | plans each ticked issue in dependency order and comments who accepted, then closes |

</div>

**Entry and exit.**

- entry: Accept batch… on a batch band (SCR-IMPL-01); ⌘↩ accepts when enabled; Esc cancels

### DLG-IMPL-02 Answer clarification { #dlg-impl-02 }

**Kind:** Sheet · **Use cases:** [UC-IMPL-04](#uc-impl-04) · **Status:** draft

**Purpose.** The question and the answer side by side with the context the agent used.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Answer clarification — BuildItOut", id: "DLG-IMPL-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { Text("Answer the question on").font(.headline); IDChip(id: "#57") }
  VStack(alignment: .leading, spacing: 4) {
    Text("implementer asked").font(.caption).foregroundStyle(.secondary)
    Text("R-CAL-007 says a department needs a call time, but the sample show has Catering without one. Should the grid show a blank cell, or block saving the show?").font(.callout)
    HStack { IDChip(id: "R-CAL-007"); IDChip(id: "R-CAL-004") }
  }.padding(8).border(.separator).cornerRadius(6).id("E1").callout(1, alignment: .topTrailing)
  DisclosureGroup("Issue context") {
    Text("Departments without a call time. Spec references: R-CAL-007 at spec 1.2.0.").font(.caption)
  }.id("E2").callout(2, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Text("Your answer").font(.subheadline)
    TextField("Answer", text: "Show a blank cell and a warning icon. Saving is allowed; the call sheet export lists the department as 'to be set'.").frame(height: 70).id("E3").callout(3, alignment: .topTrailing)
  }
  HStack {
    Text("Recorded as a comment by ana, Developer").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Cancel")
    Button("Send answer").buttonStyle(.borderedProminent).id("E4").callout(4, alignment: .top)
  }
}
.padding(16).frame(width: 560)
```

**States.**

- state changed: the issue is no longer at needs-clarification → the sheet shows what changed and the answer already given

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Question | the agent's question comment and the agent that asked | read-only; requirements it cites are chips |
| Issue context | the issue's body and spec references | collapsible |
| Answer | a text field | plain text; Send answer is enabled when it is not empty |
| Send answer | the primary button | adds the comment under the person's actor and sets feedback-provided |

</div>

**Entry and exit.**

- entry: Answer… on an amber row (SCR-IMPL-01) or on a waiting session (SCR-SESS-02); ⌘↩ sends; Esc cancels and keeps the draft

### SCR-IMPL-01 Queue by work item { #scr-impl-01 }

**Kind:** View · **Use cases:** [UC-IMPL-01](#uc-impl-01), [UC-IMPL-02](#uc-impl-02), [UC-IMPL-03](#uc-impl-03), [UC-IMPL-04](#uc-impl-04), [UC-IMPL-10](#uc-impl-10), [UC-IMPL-11](#uc-impl-11), [UC-IMPL-14](#uc-impl-14) · **Status:** draft

**Purpose.** The Developer's home. One list, grouped by work item, saying what to do next and doing it.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Queue by work item — BuildItOut", id: "SCR-IMPL-01", device: .desktop, chrome: "macos")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack(spacing: 8) {
      Text("Queue").font(.title2)
      Spacer()
      HStack(spacing: 6) {
        Button("Add task", systemImage: "plus")
        Button("Run next", systemImage: "play.fill")
        Button("Start queue", systemImage: "forward.fill").buttonStyle(.borderedProminent)
      }.id("E4").callout(4, alignment: .topTrailing)
    }
    HStack(spacing: 6) {
      Image(systemName: "arrow.right.circle")
      Text("Next: answer #57 on F-12, then run #41").font(.callout)
    }.padding(6).border(.separator).cornerRadius(6).id("E6").callout(6, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-12"); Text("Call times per department").font(.headline)
        Text("6 issues · 1 in-progress · 1 needs-clarification · 4 ready").font(.caption).foregroundStyle(.secondary)
        Spacer()
        Text("Next: answer #57").font(.caption)
      }
      List {
        Row("#40 Add call-time model", subtitle: "R-CAL-004 · high · wave 1", detail: "done").id("E2").callout(2, alignment: .topTrailing)
        Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · high · wave 2 · in-progress, session running", detail: "Open session").selected()
        Row("#57 Departments without a call time", subtitle: "R-CAL-007 · medium · needs-clarification, entry failed (clarification)", detail: "Answer…")
        Row("#58 Export the call sheet to PDF", subtitle: "R-CAL-010 · medium · ready, waits for #41", detail: "Wait for #41")
      }
    }.id("E1").callout(1, alignment: .topTrailing)
    VStack(alignment: .leading, spacing: 6) {
      HStack(spacing: 8) {
        IDChip(id: "F-14"); Text("Crew availability calendar").font(.headline)
        Spacer()
        Button("Accept batch…").buttonStyle(.borderedProminent)
      }
      Text("Batch of 4 issues filed by queue-analyst, not accepted").font(.callout).padding(6).border(.separator).cornerRadius(6).id("E3").callout(3, alignment: .topTrailing)
    }
    VStack(alignment: .leading, spacing: 4) {
      Text("Needs review").font(.headline)
      HStack(spacing: 8) { Text("#61 Crew photo upload fails"); Pill(text: "triage", tint: "#868e96"); Spacer(); Button("Triage") }
    }.id("E5").callout(5, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("#41 Add call-time grid").font(.headline)
    HStack { Pill(text: "in-progress", tint: "#1c7ed6"); Pill(text: "entry in-progress", tint: "#2f9e44") }
    Text("Select a row to read the issue.").font(.caption).foregroundStyle(.secondary)
  }.padding(10).frame(width: 300)
} terminal: {
  AgentDock(tabs: ["Implementer · #41", "Terminal"])
}
```

**States.**

- state empty: no implementation issues → 'Nothing to implement'; spec-ready work items are listed with Decompose
- state stale: a refresh failed → banner naming the failed command with Retry and Show log (PAT-5)
- state waiting-on-person: every runnable issue waits for an answer or a review → the next strip lists the answers and reviews, and Start queue is disabled
- state running: a session holds an entry → its row shows the session dot and the issue is locked; Start queue shows 'Running · stops at first question'

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Work item groups | implementation issues grouped by work item, in the order `sio plan` records | a header shows the work item chip, title, a count per label and the group's next action; groups collapse |
| Issue rows | `sio issues list` joined with `sio issues queue` | a row shows ID chip, title, priority, label pill, queue entry state and one next action button; needs-clarification rows are amber; a waiting row names the issue it waits for; Return opens the issue (SCR-IMPL-02) |
| Batch band | a work item whose issues are at ready with no planned entries | reads 'Batch of 4 issues filed by queue-analyst, not accepted'; Accept batch… opens DLG-IMPL-01 |
| Queue controls | the entries of the queue and the plan | Run next starts the next runnable issue in a new session; Start queue runs entries in order, one new session each, and stops at the first question or failure; Add task opens a task issue form for the work item |
| Needs review group | issues at triage or feedback-provided | Triage starts the issue-reviewer agent over them through DLG-SESS-01 |
| Next strip | derived from the rows above | one sentence naming the next action for the whole project, as a link that performs it |

</div>

**Entry and exit.**

- entry: Queue in the view picker (⌘1); the home view for the Developer (APP-8)
- Selecting a row shows the issue detail in the inspector (SCR-IMPL-02)
- ⌘↩ on a batch band or on a ready issue opens the sheet that decides it (DLG-IMPL-01, DLG-SESS-01); Esc closes it
- Answer… on an amber row opens DLG-IMPL-02; Review on an in-review work item opens Review (SCR-REV-01, ⌘3)
- Changes made elsewhere update rows within five seconds (PAT-9)

### SCR-IMPL-02 Issue detail { #scr-impl-02 }

**Kind:** Pane · **Use cases:** [UC-CST-01](reports.md#uc-cst-01), [UC-IMPL-02](#uc-impl-02), [UC-IMPL-03](#uc-impl-03), [UC-IMPL-06](#uc-impl-06), [UC-IMPL-13](#uc-impl-13), [UC-IMPL-14](#uc-impl-14) · **Status:** draft

**Purpose.** Everything about one issue on one page: where it comes from, what the agent did, what it cost.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Issue detail — BuildItOut", id: "SCR-IMPL-02", device: .desktop, chrome: "macos")

SIOWindow(app: "BuildItOut", context: "CallSheet ▸ CallSheet-macOS", views: ["Queue", "Sessions", "Review", "Verify", "Bugs", "Ledger"], view: "Queue", role: "Developer", selection: "CallSheet-macOS") content: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Queue").font(.title2)
    List {
      Row("#40 Add call-time model", subtitle: "R-CAL-004 · done", detail: "in-review")
      Row("#41 Add call-time grid", subtitle: "R-CAL-004, R-CAL-006 · done", detail: "in-review").selected()
      Row("#57 Departments without a call time", subtitle: "R-CAL-007", detail: "needs-clarification")
    }
  }.padding(12)
} inspector: {
  ScrollView {
    VStack(alignment: .leading, spacing: 10) {
      VStack(alignment: .leading, spacing: 4) {
        HStack { IDChip(id: "#41"); Pill(text: "in-review", tint: "#7048e8"); Pill(text: "high", tint: "#e8590c") }
        Text("Add call-time grid").font(.headline)
        Text("Queue entry: done · run r-41-a3f9 · 14 min").font(.caption).foregroundStyle(.secondary)
        Button("Review work item F-12").buttonStyle(.borderedProminent)
      }.id("E1").callout(1, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) {
        Text("Trace").font(.subheadline)
        HStack { IDChip(id: "F-12"); IDChip(id: "R-CAL-004"); IDChip(id: "R-CAL-006"); IDChip(id: "TC-CAL-004.2"); IDChip(id: "UC-DES-12") }
      }.id("E2").callout(2, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) {
        Text("Specification references").font(.subheadline)
        Text("R-CAL-004 Call time per department · spec 1.2.0").font(.caption)
        Text("R-CAL-006 Call-time grid layout · spec 1.2.0").font(.caption)
      }.id("E3").callout(3, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) {
        Text("Hand-off evidence").font(.subheadline)
        Label("Tests failing before: 6 of 6 · passing after: 6 of 6", systemImage: "checkmark.circle")
        Label("Documents commit present · rescan clean", systemImage: "checkmark.circle")
        Label("Challenger: no findings", systemImage: "checkmark.circle")
        Label("Ledger row for R-CAL-006: missing", systemImage: "exclamationmark.triangle")
      }.font(.caption).id("E5").callout(5, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) {
        Text("Cost").font(.subheadline)
        Text("implement 182k in / 21k out · challenge 40k in / 3k out").font(.caption)
        Text("Total 246k tokens · price not configured").font(.caption).foregroundStyle(.secondary)
      }.id("E6").callout(6, alignment: .topTrailing)
      VStack(alignment: .leading, spacing: 4) {
        Text("Comments").font(.subheadline)
        Text("implementer · 14 min ago · Hand-off: tests failing then passing, docs commit 3e8a1c").font(.caption)
        Text("ana · Developer · 1 h ago · Batch accepted").font(.caption)
      }.id("E4").callout(4, alignment: .topTrailing)
    }.padding(10)
  }.frame(width: 380)
} terminal: {
  AgentDock(tabs: ["Terminal"], lines: ["$ "])
}
```

**States.**

- state no evidence: the issue is before in-review → 'The agent has not handed off yet' with the session, if any
- state locked: an active queue entry holds the issue → edit, relabel and close are disabled with the holding run named

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Header | the issue: number, title, type, label, priority, queue entry | label pill and entry state as text; the primary action is the issue's next action |
| Trace chips | the issue's links, requirement references and work item | each chip opens its item in the doc viewer or trace (SCR-DOC-01, SCR-TRC-01) |
| Specification references | `--spec-ref` citations at the version the issue cites | shown with title and version; a reference to a moved version is marked |
| Comments | the issue's comments by person and agent, in order | read-only here; a comment box adds one under the person's actor |
| Hand-off evidence | the agent's hand-off: tests failing then passing, the documents commit, the rescan, the challenger's result | missing parts are listed as missing, never hidden; commit and test rows open the diff (SCR-REV-03) |
| Cost | `sio-cost report --by task` for the issue | tokens by task and model; money only when prices are configured |

</div>

**Entry and exit.**

- entry: Return on a queue row (SCR-IMPL-01), a ⌘K quick open of an issue number, or a chip in any app (APP-7)
- Open worktree opens the issue's worktree in the person's editor, for a hand edit (UC-IMPL-13)

### SCR-IMPL-04 Requirements status (ledger) { #scr-impl-04 }

**Kind:** View · **Use cases:** [UC-IMPL-07](#uc-impl-07) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Ledger table | `sio-docs ledger status --pending` | requirements implemented at an older version, with the clauses to apply |

</div>

**Entry and exit.**

- entry: Ledger in the view picker (⌘6)

### SCR-IMPL-05 Handoffs and reconciliation { #scr-impl-05 }

**Kind:** View · **Use cases:** [UC-IMPL-08](#uc-impl-08) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Hand-offs and suspects | `sio reconcile` dry run and `sio-docs suspects` | each hand-off and suspect item with Apply after confirmation |

</div>

**Entry and exit.**

- entry: Ledger view, Reconcile tab (⌘6)

### SCR-IMPL-06 Forge sync { #scr-impl-06 }

**Kind:** View · **Use cases:** [UC-IMPL-09](#uc-impl-09) · **Status:** stub

**Purpose.** Outlined only; the full design belongs to BuildItOut's own repository.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Conflicts | `sio issues sync --status` and `sio issues list --sync conflicted` | both sides of each conflict with an explicit choice |

</div>

**Entry and exit.**

- entry: Ledger view, Forge tab (⌘6)

## UX requirements

### UXR-IMPL-001 One issue per clean agent session { #uxr-impl-001 }

A fresh session per issue keeps context small, attributes cost and prevents one issue's assumptions leaking into the next.

| | Statement |
|---|---|
| C1 | Every issue the app runs MUST start a new agent session; a session MUST NOT be reused for a second issue or kept after its entry finishes. |
| C2 | The session's hand-off MUST carry the issue number and the run id returned by the queue, never an environment value from another session. |
| C3 | The app MUST NOT send a prompt for one issue into a session that holds another. |
| C4 | A Start queue run SHOULD end each session before the next begins and MUST stop at the first question or failure. |
| V1 | Start a queue of three issues; three sessions are listed, each with one issue and a distinct run id, and none shares a transcript. |
| V2 | Fail the second issue; the third is not started. |
