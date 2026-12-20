---
id: UC-DEF-03
title: Review an agent-drafted feature
status: active
version: 0.1.0
rev: 0
maturity: draft
area: DEF
persona: [PER-PO]
actors: [definition-reviewer agent]
serves: [F-DEF-2]
realizes: [F-DEF-2.UC-1]
satisfies: [F-DEF-2.AC7]
screens: [SCR-DEF-02, SCR-DOC-03, DLG-CMN-02]
source: [SRC-2#UC-DEF-03]
hash: 9cdac7608bcd
pins: [definition@0.2.0]
---

G1: Read an agent's draft against the approved wording, with the reviewer's findings, and comment until it says what is wanted.
P1: A feature or change request is at ready (or triage while the agent drafts) and the person is its owner.
T1: The person opens the Inbox row "Review feature F-12" or selects the card on the board and presses Return.
S1: Feature detail opens on the draft (SCR-DEF-02): header with ID chip, stage and overlays; the clauses (goal, capabilities, acceptance criteria), use cases and personas.
S2: The person switches the clause list from Current to Agent draft; changed clauses are marked and the current wording sits beside the draft's (SCR-DEF-02, SCR-DOC-03).
S3: The reviewer's findings are listed in the right pane with the clause each concerns; selecting one scrolls to the clause.
S4: The person selects a clause and chooses Comment…, writes feedback and chooses whether it is a note to the agent or a request to revise; the comment composer closes (DLG-CMN-02).
S5: For a request to revise, the issue is labelled feedback-provided and the agent is started again on the same issue; its tab shows the redraft (SCR-SESS-01).
S6: When the agent labels the item ready again, the Inbox row returns with "revised" and the diff to the previous draft.
X1: S2 — there is no approved wording yet (a new feature) → the draft is shown alone, with every clause marked new.
X2: S5 — an agent session for the issue is already working → the comment is added and the agent is not started a second time.
X3: S1 — the draft changed since the person opened it → a strip "Changed meanwhile" offers Show changes (PAT-9).
O1: Comments are recorded on the issue as comments by `human:<alias>`; the draft, the reviewer's findings and the person's comments remain as the item's history.
K1: Reading and commenting are not a gate; the gate is UC-DEF-04.
W1: `sio issues show N --full`, `sio issues comments N`; `sio-docs show F-12 --prose` and `sio-docs lens F-12` for the draft; `sio issues comment N --body …` and `sio issues label N --set feedback-provided`.
