# The SpecItOut suite: design

This is the design of the desktop apps that carry a SpecItOut or VibeItOut project through its whole
lifecycle: setting up and initializing projects, defining features, designing, specifying, implementing,
reviewing, verifying, correcting, accepting and releasing, and, for VibeItOut prototypes, prompting,
running the queue and graduating. People reach a project's documents, issue queues and agent sessions
through these apps, without juggling terminal windows and chat sessions.

## The suite

The lifecycle is split across **five focused apps** over one shared core and one shared UI kit
([UXD-1](decisions.md)). Each app owns the stages and gates of one kind of work. All of them open the same
workspace, show the same inbox and list the same agent sessions, so moving to another app loses nothing.

| App | Owns | Mainly for | In this design |
|---|---|---|---|
| **SpecItOut**, the hub | setup, workspaces, initialization, definition, specification, acceptance and release, trace, documentation sites, the vault, reports | Product Owner, Spec Maintainer, workspace owner, solo developer | in full |
| **BuildItOut** (new) | the implementation queue, agent supervision, code review, verification, bugs and corrections in SpecItOut projects | Developer, QA tester | outline |
| **VibeItOut** | prototypes: prompt, plan, run, answer, audit, graduate | Prototyper | outline, with the tutorial's screens in full |
| **MockItOut** | the design tier: mockitdown screens, flows, compare, components | UX designer | outline; full design in its own repository |
| **ArchItOut** | the architect bridge: verdicts, architect review, architecture items, spec-ready | Architect | outline; full design in its own repository |

The **shared kit** is the part of every window that is the same in every app. That is the sidebar with the
workspace, the inbox, the agent dock, the inspector, Acting as, quick open, the documentation viewer with
annotation, the trace views and the gate sheet. It is designed once, in the *Shared kit* section.

## Principles

1. **The apps are optional and hold no process state.** Every read and write goes through the plugins'
   clients (`sio`, `vio`, `sio-docs`, `vio-docs`, `sio-vault`). Everything an app does can be done from an
   agent session or a terminal, and every use case says how in its *Without the app* clause.
2. **Agents work in the open and never approve.** Agent sessions run in the project folder with the
   project's plugin and appear in the agent dock of every app. A person decides every gate, in a sheet that
   shows the evidence.
3. **Status is derived.** A feature's place on a board, an issue's state and a run's progress are computed
   from labels, queue entries, versions and git. Nobody drags a card into a state.
4. **One inbox, decided where it belongs.** Every app lists every decision waiting on the acting role. A
   decision is taken in the app that owns its evidence; other apps link to it.
5. **IDs are chips.** Every ID anywhere links to its item, its trace and its owning app.
6. **Labels as the plugins name them.** Where this design needs a command or label that the plugins do not
   have yet, it says so (UXQ-1) instead of inventing one.

## Where it comes from

This design builds on the SpecItOut-UX proposal (SRC-2), the end-to-end and workflow proposals (SRC-3,
SRC-5), the VibeItOut, MockItOut and ArchItOut proposals (SRC-4, SRC-6, SRC-7), and on three earlier apps:

- the original SpecItOut app (SRC-8): registry-owned terminal sessions, role sessions, trust handling, the
  vault viewer;
- BusySpec Monitor (SRC-9): hook-based agent activity, the waiting-for-you signal, permission cards, the
  completion sentinel;
- MkDocs Viewer (SRC-10): overlay builds that never touch the repository, and source-line-stamped
  annotation.

The decision to split the lifecycle into a suite is SRC-11.

## How to read it

- **The suite** covers the apps' windows and views (APP-), the interaction patterns (PAT-), the state models
  (ST-), the journeys of each persona (JR-), the decisions and open questions (UXD-, UXQ-) and the rules for
  every app.
- **Shared kit** and **SpecItOut** hold use cases with every step, alternative and outcome, plus screens
  with mockups and UX requirements.
- **BuildItOut, VibeItOut, MockItOut and ArchItOut** are outlines. They fully write only the use cases and
  screens that a persona tutorial walks through; the rest are short stubs that state the goal.
- Personas are defined in the definition (PER-). Features and their acceptance criteria (F-) are the
  definition's; each use case here names the feature it serves and the criteria it satisfies.
- The User Guide's **tutorials** walk each persona through their work across the apps, step by step, on
  the screens designed here.
