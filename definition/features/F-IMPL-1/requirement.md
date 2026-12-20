---
id: F-IMPL-1
title: Queue by work item and one clean session per issue
status: active
version: 0.2.0
rev: 0
page: FEAT.IMPL
slot: features
order: 1
source: [SRC-2#UC-IMPL-01, SRC-2#UC-IMPL-02, SRC-2#UC-IMPL-03, SRC-2#UC-IMPL-10, SRC-2#UC-IMPL-11, SRC-2#UXD-29]
requires: [F-SUITE-1]
hash: be040a8554ba
---

G1: A developer sees, for each work item, which implementation issue to do next and runs it in its own clean agent session.
C1: The implementation issues of a work item are gathered in dependency order, each with its label, the state of its queue entry and the next action the queue allows.
C2: A batch of issues that the queue-analyst agent filed is accepted as a whole, once the agent states that no question is open; accepting plans every issue in the queue.
C3: The developer adds a task issue to a batch for work the specification does not make obvious; the task cites its work item and a requirement or decision.
C4: Each issue is run in a new agent session that receives only that issue and its run id: tests first, then the implementation, then the documents.
C5: Issues waiting for triage or review of feedback are reviewed by an agent, and the recorded order (priority, dependencies, waves) is shown.
C6: An issue that holds an active queue entry is protected: only the run that holds it may edit, relabel or close it.
AC1: Every implementation issue of a work item is listed under it in dependency order, with its label, queue state and next action (UC-3).
AC2: No run is offered for an issue whose dependencies are unfinished or whose label does not allow the action (UC-3).
AC3: A batch whose analysis lists an open question cannot be accepted; accepting a batch creates one planned queue entry per issue (UC-1).
AC4: Each accepted issue carries a comment naming who accepted the batch, in which role, and when (UC-1).
AC5: Running an issue starts one new session whose context is that issue alone; two issues never share a session (UC-2).
AC6: When a session ends, the issue shows the queue entry as done or failed and the label the agent left; the app sets no label of its own (UC-2).
AC7: An edit, relabel or close of an issue that holds an active queue entry is refused, and the reason names the holding run (UC-2).
A1: F-SUITE-1
N1: BuildItOut serves SpecItOut implementation projects only; prototypes are VibeItOut's, which has no batch gate and no review labels.
N2: The UX proposal's `accepted` label and its work-item object do not exist in the plugins. Acceptance is the planned queue entries plus a comment, and a work item is derived from the links and requirement references of its issues (UXQ-1).
