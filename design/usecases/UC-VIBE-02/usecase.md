---
id: UC-VIBE-02
title: Prompt a change
status: active
version: 0.1.0
rev: 0
maturity: draft
area: VIBE
persona: [PER-PROTO]
actors: [chat session running the vibe-change skill]
serves: [F-VIBE-2]
realizes: [F-VIBE-2.UC-1]
satisfies: [F-VIBE-2.AC1, F-VIBE-2.AC2, F-VIBE-2.AC3, F-VIBE-2.AC4, F-VIBE-2.AC5]
screens: [SCR-VIBE-02, SCR-SESS-01]
flow: FL-VIBE-01
source: [SRC-4#14, SRC-4#vibe-change]
hash: 646c714e7440
pins: [definition@0.2.0]
---

G1: Say what is wanted in plain words and have it defined, designed, specified and queued as ready issues, without any code being written by the conversation.
P1: A prototype is open and not frozen; the vibeitout plugin is enabled for it.
T1: The person opens the Prompt view (⌘1) and types in the chat session in the dock, or sends a prompt from another view (UC-VIBE-07).
S1: The app checks that the prototype's folder is trusted by Claude before it types into the session; if not, the dock says "Claude is waiting for you to answer the folder trust prompt in the terminal" and holds the prompt (SCR-SESS-01).
S2: The chat session runs the `vibe-change` skill: it classifies the prompt as feature, change, bug, refactor or question (SCR-VIBE-02).
S3: For a feature or change, the session writes or amends the definition (a feature with criteria), the design when there is a user interface (use cases, screens, mockups), and the specification (requirements with test cases TC-n); each stays a draft until the session records it (SCR-VIBE-02).
S4: The session files an issue per piece of work at `ready`, quoting the prompt verbatim and citing the requirements (SCR-VIBE-02).
S5: The Prompt view lists, as ID chips, the items the prompt created or changed and the issues filed, with a link to each; the documents version has gone up by a minor release (SCR-VIBE-02).
S6: The person reads the chips; clicking one opens the item in the as-built site (UC-VIBE-06), clicking an issue chip opens it in the Run view (UC-VIBE-04).
S7: Filed issues are queued as planned if the person chose "Queue after each prompt" in the Prompt view; otherwise they wait at ready until the person adds them (SCR-VIBE-01).
X1: S2 — the prompt is a question → the session answers in the chat; no item is created and the chips list is empty.
X2: S2 — the prompt is too vague to specify → the session asks its question in the chat first; the person answers in the same session and nothing is written meanwhile.
X3: S3 — another session holds a draft of the same item (a `.draft` folder exists) → the Prompt view names the other session and the session waits; two writers never draft one item (PAT-2).
X4: S4 — a command fails → the session shows the failure in the dock and the Prompt view says which items were written before it; the person can ask the session to continue.
X5: T1 — the prototype is frozen → the Prompt view is read-only (UXR-VIBE-002).
O1: Documents and ready issues exist, each issue quoting the prompt; commits carry the trailers `Issue:` and `Docs:` once built; the chat transcript stays in the session.
K1: No gate; a prototype has no approvals (UXR-VIBE-003).
W1: In a Claude session in the prototype folder: describe the work; the `vibe-change` skill defines, designs, specifies and files issues (`vio issues list --label ready` lists them); `vio issues enqueue --action implement --plan <ids>` queues them.
