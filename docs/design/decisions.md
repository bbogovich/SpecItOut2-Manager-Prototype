# Decisions and open questions

## Decisions

### UXD-1 A suite of five focused apps over one core { #uxd-1 }



| | Statement |
|---|---|
| D1 | The lifecycle is served by five apps — SpecItOut, MockItOut, ArchItOut, BuildItOut and VibeItOut — over one shared core and one shared UI kit, rather than by one app with role modes. |
| Y1 | Each app shows only one kind of work, so its views, toolbar and inbox stay small; the designer's canvas, the developer's queue and terminals, and the PO's board never compete for one window. Each app can be released on its own schedule and its full design lives in its own repository. Sharing the core and kit keeps the cost of five apps near that of one: the logic, the window shell, the inbox and the agent dock are written once. |
| A1 | One app with Acting as switching modes (SRC-2's proposal): rejected; seven role layouts in one window made every view carry controls for others, and the window could not serve a prototype and a product equally. |
| A2 | Separate apps with nothing shared: rejected; decisions and agents waiting in another app would be invisible, which is the problem the user wanted solved. |

### UXD-2 SpecItOut is the hub { #uxd-2 }



| | Statement |
|---|---|
| D1 | SpecItOut owns setup, workspaces, initialization, definition, specification, acceptance and release, trace, the vault and reports, and is the app every installation has. |
| Y1 | Setup and the workspace serve every app, and the Product Owner — who starts and ends the lifecycle — works there. Read-only views of any item, used when a sibling app is not installed, need one home. |
| A1 | A separate launcher app: rejected; one more window with no work of its own. |

### UXD-3 Agent sessions belong to the workspace { #uxd-3 }



| | Statement |
|---|---|
| D1 | Agent sessions are owned by a session host shared by the suite, not by an app window; every app lists and attaches to every session of the workspace. Phase 1: the host runs inside whichever app started the session, and the session ends when that app quits (with a warning). Phase 2: a per-user host process keeps sessions running when every app quits. |
| Y1 | Switching to the app of another role must not hide or end the agents working for the first. The original app's registry-owned sessions (SRC-8) already survived navigation; the suite extends that across apps. |
| A1 | Sessions owned by each app: rejected; a solo developer would lose track of agents in apps they are not looking at. |
| A2 | A per-user host from the start: deferred; it needs a process the person can see and stop, and its lifecycle is UXQ-2. |

### UXD-4 Every app shows the whole inbox; decisions are taken in the owning app { #uxd-4 }



| | Statement |
|---|---|
| D1 | The inbox of every app lists every decision waiting on the acting role, from every app; a decision the current app owns opens its gate sheet in place, others show Open in <App>. |
| Y1 | The person sees everything waiting in one place, wherever they are, but each gate keeps one home with the right evidence views, so no app needs the evidence views of another. |
| A1 | Each app's inbox shows only its own decisions: rejected; the solo developer would check five inboxes. |
| A2 | Any app can decide any gate: rejected; the evidence for a code review (diffs by requirement) or a design (compare) would have to be built into every app. |

### UXD-5 Labels and states as the plugins name them { #uxd-5 }



| | Statement |
|---|---|
| D1 | The apps show the label names and states the plugins use as built (ST-2 to ST-5); names the UX proposal used but the plugins lack (needs-review, accepted, architect-review) are not shown. Where a use case needs something the plugins lack, the design says so and names the missing command (UXQ-1). |
| Y1 | The apps are thin clients (F-SUITE-5); showing invented states would contradict what an agent session or the forge shows. |
| A1 | Map the proposal's names onto the plugins' in the app: rejected; two vocabularies for one thing. |

### UXD-6 Annotations become issues, notes or prompts { #uxd-6 }



| | Statement |
|---|---|
| D1 | Annotations on any documentation site are drafts on this machine until filed; filing makes them an issue, a clarification, a page note, or a prompt to an agent whose draft the person reviews. Their anchor (page, source line, heading path, quoted text) travels with the issue. |
| Y1 | The earlier viewers kept annotations in a viewer-only store or a review batch file, outside the issue flow; filed as issues, they join the lifecycle and the inbox. |
| A1 | Keep annotations as a separate review store in the repository: rejected; a second place for feedback. |

### UXD-7 The terminal is the agent's own interface { #uxd-7 }



| | Statement |
|---|---|
| D1 | Agent sessions run in an embedded terminal by default: the agent CLI with the project's plugin, exactly as in a terminal window. A chat transcript view (structured messages and permission cards) is an optional transport. In both, permission and trust prompts are answered by the person; the app never answers or types into them. |
| Y1 | The terminal shows the plugin's own interface, skills and prompts without translation; the chat view is better for a quick question but depends on the agent CLI's structured output, which changes more often. |
| A1 | Chat only: rejected; slash commands, the plugin's prompts and resuming a session behave differently than in the terminal people know. |

### UXD-8 Mockups in mockitdown, the SwiftUI pack first { #uxd-8 }



| | Statement |
|---|---|
| D1 | Every screen mockup is a mockitdown file in the SwiftUI pack, built from shared components in design/mockups/sio/shell.mockitdown; the Windows and Linux twins will get the same screens in the Qt pack once it exists. |
| Y1 | The mockups stay diffable text, render in the documentation site, and match the platform the suite is built for first. |
| A1 | Pictures from a drawing tool: rejected; not reviewable as a change. |

## Open questions

### UXQ-1 Client commands the apps need that the plugins lack { #uxq-1 }



| | Statement |
|---|---|
| Q1 | Which missing client commands are needed by the MVP use cases, and who adds them to the plugins? |
| O1 | Compose them in the apps' core from existing commands: the inbox from issue lists per project, the trace from sio-docs output, review maps from git and the ledger. |
| O2 | Add the commands to the plugins first (sio inbox, sio work, sio verdict, sio review map, sio trace, JSON from sio-docs), so agents and apps share them. |
| R1 | O2 for anything that records a decision or a state (verdict, work items, accepted), so agents and people stay under one rule; O1 for read-only views until the commands exist. |

### UXQ-2 Sessions surviving every app quitting { #uxq-2 }



| | Statement |
|---|---|
| Q1 | When the person quits the last app of the suite, do the agent sessions keep running? |
| O1 | No: the last app warns and ends them (phase 1 of UXD-3). |
| O2 | Yes: a per-user session host keeps them, shown in the menu bar, and the apps reattach on launch. |
| R1 | O1 for the first release; O2 when the session host exists. |

### UXQ-3 Where the Product Owner tries a build { #uxq-3 }



| | Statement |
|---|---|
| Q1 | Acceptance items need the PO to run the build; SpecItOut owns acceptance but builds and runs live in BuildItOut. Where does the PO run it? |
| O1 | SpecItOut asks BuildItOut to build and launch the work item's build, and records the result back in SpecItOut. |
| O2 | SpecItOut runs a build command itself from the implementation project's sdd.json. |
| R1 | O1, so building stays in one app; with BuildItOut missing, SpecItOut shows the build command. |

### UXQ-4 Personas not yet validated { #uxq-4 }



| | Statement |
|---|---|
| Q1 | The nine personas are assumed, not observed; which are real and do the apps fit their days? |
| O1 | Validate through the tutorials: one person per persona walks their tutorial and the usability table is filled in. |
| R1 | O1 before any app's design moves past draft. |

### UXQ-5 BuildItOut and VibeItOut converging { #uxq-5 }



| | Statement |
|---|---|
| Q1 | Both apps run a queue of issues with one fresh agent per issue; should they become one app with two project kinds? |
| O1 | Keep them separate: a prototype has no gates, reviews or verification; a VibeItOut window stays simple. |
| O2 | Merge them: one Queue and Sessions implementation, with the prototype hiding what it lacks. |
| R1 | O1 for now; the shared kit already shares the queue view and the agent dock, so merging later stays cheap. |
