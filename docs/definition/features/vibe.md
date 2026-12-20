---
title: "Features: Prototypes"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.VIBE
---

# Features: Prototypes

**App:** VibeItOut. **Stage:** Prototype.

### F-VIBE-1 — Start a prototype from a description

**Problem.** A prototype needs three kinds of storage and a set of agent settings before the first prompt can be written. Doing that by hand is where people lose the first hour.

**Change.** The person gives a name and a description; the suite shows what will be created and creates it on confirmation, then opens the prototype ready for its first prompt.

**F-VIBE-1.UC-1 — Start a prototype**

**Actor:** PER-PROTO

**Precondition:** A workspace is open and a folder for the prototype exists or can be created.

**Goal:** Go from a description to an empty, ready prototype in one sitting.

**Outcome:** The prototype is in the workspace with an empty queue, a stopped run, and a prompt waiting.

### F-VIBE-2 — Change a prototype by prompting

**Requires:** F-VIBE-1

**Problem.** Prototypers think in prompts, but a prompt that goes straight to code leaves no record and no way to check the result. Documents written afterwards drift.

**Change.** Each prompt is turned into documents first and queued work second. The conversation never edits code, so every code change is a queued issue with a trail back to the words that asked for it.

**F-VIBE-2.UC-1 — Prompt a change**

**Actor:** PER-PROTO

**Precondition:** A prototype is open.

**Goal:** Say what is wanted and have it defined, designed, specified and queued.

**Outcome:** Documents and ready issues exist for the prompt; nothing in the code changed.

**F-VIBE-2.UC-2 — Plan from a document**

**Actor:** PER-PROTO

**Precondition:** A prototype is open and the person has a document describing the work.

**Goal:** Turn a long document into an ordered, queued plan.

**Outcome:** A source record, a plan and ordered issues exist; the queue holds them as planned.

### F-VIBE-3 — Run the queue with health in the loop

**Requires:** F-VIBE-2

**Problem.** A queue of prompts is only useful if agents can work it without piling on one another's mistakes. A long single session forgets, and a red build compounds.

**Change.** One fresh agent per issue, a floor every issue must meet, and a health check that holds back features while the code is red. The person plays, pauses and stops the run, and reads its state in a glance.

**F-VIBE-3.UC-1 — Run the queue**

**Actor:** PER-PROTO

**Precondition:** A prototype is open with issues ready or planned.

**Goal:** Build the queued issues, one fresh agent each, and stay in control of the run.

**Outcome:** Finished issues are closed with linked commits; failed ones show why.

**F-VIBE-3.UC-2 — Read the state and health**

**Actor:** PER-PROTO

**Precondition:** A prototype is open.

**Goal:** Know in a glance whether the run is healthy and what changed.

**Outcome:** The person has the five-line status and health, and knows whether an audit is due.

### F-VIBE-4 — Answer parked questions

**Requires:** F-VIBE-3

**Problem.** An agent that must guess builds the wrong thing; one that stops silently wastes the evening.

**Change.** The agent parks the question and moves on; the person answers when ready and the issue rejoins the queue.

**F-VIBE-4.UC-1 — Answer a parked question**

**Actor:** PER-PROTO

**Precondition:** At least one issue is waiting on a question.

**Goal:** Settle an agent's question so its issue builds.

**Outcome:** The answer is on the issue; it is ready and queued; blocked issues are released.

### F-VIBE-5 — Read what was built and prompt about it

**Requires:** F-VIBE-2

**Problem.** Documents written by agents are only trusted if they are easy to read and easy to question.

**Change.** The site shows what is built, marks what is new, and any sentence or line can start a prompt about itself.

**F-VIBE-5.UC-1 — Read what changed**

**Actor:** PER-PROTO

**Precondition:** The prototype has built documents.

**Goal:** See what the prototype now says and what is different since last time.

**Outcome:** The person is up to date and the last-look pointer has moved.

**F-VIBE-5.UC-2 — Prompt about an item or code**

**Actor:** PER-PROTO

**Precondition:** The person is reading an item, clause or code line.

**Goal:** Ask for a change at the exact place being read.

**Outcome:** A prompt with the citation is in the chat session.

### F-VIBE-6 — Audit and graduate

**Requires:** F-VIBE-3

**Problem.** A prototype that runs long collects drift; one that is never graduated leaves its lessons in a repository nobody maintains.

**Change.** Audits keep the record straight while the prototype lives. Graduation is the person's decision, with a checklist, and the prototype stays as it was.

**F-VIBE-6.UC-1 — Run an audit**

**Actor:** PER-PROTO

**Precondition:** Health says an audit is due, or the person asks for one.

**Goal:** Bring documents and code back in line with each other.

**Outcome:** Documents are corrected, refactor issues are queued, and the audit is marked done.

**F-VIBE-6.UC-2 — Graduate a prototype**

**Actor:** PER-PROTO

**Precondition:** The prototype has a stopped run and passes or accepts its readiness checks.

**Goal:** Move the idea into SpecItOut projects and keep the prototype as a record.

**Outcome:** New SpecItOut projects exist; the prototype is frozen and read-only.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
