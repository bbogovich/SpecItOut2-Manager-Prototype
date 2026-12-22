# Agent sessions

**App:** Shared kit · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-SESS-01 Start an agent session on an item { #uc-sess-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | implementer agent, reviewer agent | — | [DLG-SESS-01](#dlg-sess-01), [SCR-SESS-01](#scr-sess-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | [FL-SESS-01](#fl-sess-01) |

**Serves.** [F-SESS-1](../definition/features/sessions.md#f-sess-1-agent-sessions-that-outlive-the-view), [F-SESS-4](../definition/features/sessions.md#f-sess-4-start-agent-work-from-an-item-by-prompt-file) · **Satisfies.** F-SESS-1.AC3, F-SESS-1.AC4, F-SESS-4.AC1, F-SESS-4.AC2, F-SESS-4.AC3

**Goal.** Start the right agent on an item, in the project's folder with the right plugin, and see it begin, without typing into the terminal.

**Preconditions.**

1. A project is open; the item is one the person may work on (for example an issue at ready, or a prototype issue).

**Trigger.** The person chooses Start agent… on an item in any app (⇧⌘R), or Start session on a project in the sidebar.

**Main success scenario.**

1. The start sheet opens with the item, the skill or agent the item's stage calls for, the project folder, the permission mode, the model and the folder's trust status (DLG-SESS-01).
2. The person reads the proposed prompt with Review prompt, changes the skill, mode or model if needed and clicks Start.
3. The app checks the project's plugin settings; they are right, so it goes on.
4. The app checks that the folder is trusted; it is, so it writes the prompt file and starts `claude` in the project folder.
5. The agent dock shows the new tab; the session reports working through its hooks (SCR-SESS-01).
6. The app tells the session to read the prompt file; the agent begins the stage's skill on the item.

**Alternatives and exceptions.**

- **3a** the project has no plugin, the other plugin or both enabled → the sheet shows the exact change to the project's settings and does not start; nothing runs (DLG-CMN-04).
- **4a** the folder is not trusted by Claude → the session starts and shows "Waiting for you in the terminal: answer the trust question"; no prompt is sent until the person has answered it in the terminal.
- **4b** the working directory would be the home folder → the sheet refuses and offers the project folder.
- **5a** `claude` cannot be started → the sheet stays open with the command, its error text and Retry (DLG-CMN-04).

**Postconditions and record.** A session exists in the workspace, in the project's folder; the prompt file is kept at `<project>/.specitout/prompts/` or the app's folder; the task is recorded for the session.

**Gate.** None. Starting an agent is not a gate; whatever the agent proposes is still decided by a person (UXR-GEN-003).

**Without the app.** `cd <project>` then `claude` (plugin enabled in the project's `.claude/settings.json`), then ask for the stage's skill, for example "Use the implement skill on #41". `sio-delegate run <function> --prompt-file prompt.md --issue 41 --background` for an unattended run; `sio-delegate status <id>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SESS-02 See what every agent is doing { #uc-sess-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-SESS-01](#scr-sess-01), [SCR-SESS-02](#scr-sess-02), [SCR-SHELL-01](shell.md#scr-shell-01) | — |

**Serves.** [F-SESS-2](../definition/features/sessions.md#f-sess-2-everyone-sees-what-every-agent-is-doing) · **Satisfies.** F-SESS-2.AC1, F-SESS-2.AC2, F-SESS-2.AC3, F-SESS-2.AC4

**Goal.** See at a glance, in any app, which agents work, which wait for me, which are idle and which failed.

**Preconditions.**

1. At least one session runs in the workspace.

**Trigger.** The person looks at the Agents section of the sidebar or opens the agent dock (⌃`); or an agent changes state and its dot changes.

**Main success scenario.**

1. The Agents section lists every session of the workspace, each with a dot: green working, amber flashing waiting for you, gray idle, red failed (SCR-SHELL-01).
2. The dock shows the same dots on its tabs, and the header of the selected tab shows project, issue, model, time in state and cost (SCR-SESS-01).
3. The person opens Agents (⌥⌘G) for the full list: app, project, task, state, since and tokens (SCR-SESS-02).
4. The person sorts or filters by state, selects a row to see the session's last events and Show or Stop it.

**Alternatives and exceptions.**

- **1a** a session's hooks are not reporting → its dot is drawn hollow with "estimated" in the tooltip and the list; the state is inferred from output (UXR-SESS-002).
- **1b** a session is working but silent for the stall time → its dot shows a warning mark and the row says "no activity for 12 min".
- **3a** no sessions → "No agents running" with Start agent… .

**Postconditions and record.** Nothing is written; the state shown is always the latest hook report.

**Gate.** None.

**Without the app.** `sio-delegate runs` lists delegated runs with their status; for interactive sessions there is no command; each session's own terminal shows its state.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SESS-03 Answer an agent that waits for you { #uc-sess-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | implementer agent | — | [SCR-SESS-01](#scr-sess-01), [DLG-SESS-02](#dlg-sess-02), [SCR-SHELL-06](shell.md#scr-shell-06) | — |

**Serves.** [F-SESS-3](../definition/features/sessions.md#f-sess-3-a-waiting-agent-is-signalled-and-reachable) · **Satisfies.** F-SESS-3.AC1, F-SESS-3.AC2, F-SESS-3.AC3, F-SESS-3.AC4, F-SESS-3.AC5

**Goal.** Notice that an agent waits for me, reach it in one step and answer it myself.

**Preconditions.**

1. A session is running and the agent needs a permission, an answer or a trust decision.

**Trigger.** The agent's hook reports that it is waiting for the person (a permission prompt or a question).

**Main success scenario.**

1. The session's dot turns amber and flashes in the sidebar, the dock tab and the Agents list; the Dock Icon badge counts waiting sessions; the Inbox gains a row "Agent waiting: Implementer · #41" (SCR-SHELL-06).
2. If the app is not frontmost and notifications are allowed, a notification names the project and the session.
3. The person clicks the row, the dot or the notification; the dock opens on that session with the terminal focused (SCR-SESS-01).
4. The terminal shows the agent's own prompt. The person reads it and answers by typing in the terminal.
5. The hook reports working; the dot turns green and the inbox row leaves every app.

**Alternatives and exceptions.**

- **4a** the session uses the chat transport → the permission request appears as a card with the tool and the exact command, and the buttons Allow once, Allow always and Deny; the person's click is sent as the decision and nothing else (DLG-SESS-02).
- **3a** the session is in an app that is not running → the app opens it (the session lives in the workspace, UXD-3) and shows the terminal.
- **5a** the person closes the session instead of answering → it ends; the inbox row clears; the item's state is unchanged.

**Postconditions and record.** The decision is the person's answer in the terminal (or the card button); Claude records it in its own transcript. The app records nothing in the project.

**Gate.** The app never answers a trust or permission prompt (UXR-SESS-001).

**Without the app.** Answer in the terminal where the session runs. For a delegated run stopped at `needs-input`: read `.specitout/delegations/<id>/question.md`, write the answer to a file, `sio-delegate answer <id> --answer-file answer.md`, then `sio-delegate status <id>`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SESS-04 Attach to a session from another app { #uc-sess-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-SESS-02](#scr-sess-02), [SCR-SESS-01](#scr-sess-01) | — |

**Serves.** [F-SESS-1](../definition/features/sessions.md#f-sess-1-agent-sessions-that-outlive-the-view) · **Satisfies.** F-SESS-1.AC1, F-SESS-1.AC2

**Goal.** Open, in the app I am in, a session another app started, and find it as I left it.

**Preconditions.**

1. A session runs, started from another app of the suite (for example BuildItOut), or by this app earlier.

**Trigger.** The person selects the session in the Agents section, or Show in Agents (SCR-SESS-02), or follows a deep link from an inbox row.

**Main success scenario.**

1. The Agents section lists the session with its app of origin (SCR-SESS-02).
2. The person clicks Show; this app's dock opens a tab attached to the same session, with its scrollback (SCR-SESS-01).
3. The person works with the session; the other app, if open, still shows it.

**Alternatives and exceptions.**

- **2a** the session's host process is a different app → the dock attaches to the session through the core; a banner says "Hosted by BuildItOut" and the session continues if that app quits (UXQ-2).
- **2b** the session ended meanwhile → the tab opens as a read-only transcript with its result (UC-SESS-06).
- **2c** two apps show the same session → input is accepted from the app that has focus; the other shows it read-only until focused.

**Postconditions and record.** Nothing is recorded; no new session is created.

**Gate.** None.

**Without the app.** Open the same terminal session, or `claude --resume <session id>` in the project folder.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SESS-05 Stop or end a session { #uc-sess-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-SESS-02](#scr-sess-02), [SCR-SESS-01](#scr-sess-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04) | — |

**Serves.** [F-SESS-1](../definition/features/sessions.md#f-sess-1-agent-sessions-that-outlive-the-view) · **Satisfies.** F-SESS-1.AC5

**Goal.** End a session on purpose, and never lose one by closing a window.

**Preconditions.**

1. A session is running or waiting.

**Trigger.** The person chooses Stop on a row of Agents, or closes the tab (⌘W), or quits the last app.

**Main success scenario.**

1. Stop asks "Stop Implementer · #41? The agent is working." with Stop, Wait and Cancel (SCR-SESS-02).
2. The person clicks Stop; the app sends the interrupt the agent understands, then ends the process after a short wait.
3. The dot turns gray, the tab shows "Ended" and keeps its transcript (SCR-SESS-01).

**Alternatives and exceptions.**

- **1a** closing a tab with a running process → the same question; Closing a tab of an idle session closes it without a question and keeps the transcript.
- T1 — quitting the last app with sessions running → the app asks "Quit and stop 2 sessions?" with Quit, Keep running in background (when the core agent is available, UXQ-2) and Cancel.
- **2a** the session does not stop → "Did not stop" with Kill and Cancel (DLG-CMN-04).

**Postconditions and record.** The session ended on the person's request; its tokens and cost were already recorded by the cost client.

**Gate.** None.

**Without the app.** Press Esc or ⌃C in the session's terminal; `/exit`; `sio-delegate` runs stop with `kill` of the run's process listed in `status.json`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-SESS-06 Read a session's transcript and cost { #uc-sess-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-SESS-01](#scr-sess-01), [SCR-SESS-02](#scr-sess-02), [SCR-CST-01](reports.md#scr-cst-01) | — |

**Serves.** [F-SESS-5](../definition/features/sessions.md#f-sess-5-cost-and-transcript-for-each-session) · **Satisfies.** F-SESS-5.AC1, F-SESS-5.AC2, F-SESS-5.AC3, F-SESS-5.AC4

**Goal.** See what a session cost and read what it did, while it runs and after it ended.

**Preconditions.**

1. A session runs or has ended.

**Trigger.** The person looks at the dock header, or selects a row in Agents and chooses Transcript.

**Main success scenario.**

1. The dock header shows the tokens so far and, when pricing is configured, the cost (SCR-SESS-01).
2. Selecting an ended session in Agents shows its transcript, read-only, with tool calls collapsed, and its token counts by model (SCR-SESS-02).
3. The person chooses Open cost report; the report opens filtered by this session's issue (SCR-CST-01).

**Alternatives and exceptions.**

- **1a** no pricing configured → tokens only; no price is estimated (F-CST-1.AC4).
- **2a** the transcript file is gone → "Transcript not found at <path>"; the totals recorded by the cost client remain.

**Postconditions and record.** Nothing is written; the app reads the transcript and the cost client's records.

**Gate.** None.

**Without the app.** `vio-cost session` or `sio-cost session` for the current session; `sio-cost report --by issue`; transcripts are at `~/.claude/projects/<folder>/<session>.jsonl`.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows

### FL-SESS-01 Start an agent session { #fl-sess-01 }

Use case [UC-SESS-01](#uc-sess-01) · screens [DLG-SESS-01](#dlg-sess-01), [SCR-SESS-01](#scr-sess-01), [DLG-CMN-04](dialogs.md#dlg-cmn-04)

**Flow chart.**

```mermaid
flowchart TD
  N1(["Start agent on an item"])
  N2{"Plugin enabled as the project's kind needs?"}
  N3{"Folder trusted by Claude?"}
  N4["Show the exact settings change; do not start"]
  N5["Start claude; show: waiting for you to answer in the terminal"]
  N6["Write the prompt file"]
  N7["Start claude in the project folder and tell it to read the file"]
  N8["Hooks report working; agent runs the skill"]:::agent
  N9{"Agent needs the person?"}
  N10[["Waiting for you: signal, person answers in the terminal"]]:::gate
  N11{"Agent finished?"}
  N12(["Result recorded: item state, tokens and cost"]):::done
  N1 --> N2
  N2 -- "yes" --> N3
  N2 -- "no" --> N4
  N3 -- "yes" --> N6
  N3 -- "no" --> N5
  N4 --> N1
  N6 --> N7
  N7 --> N8
  N8 --> N9
  N9 -- "yes" --> N10
  N9 -- "no" --> N11
  N10 --> N8
  N11 -- "yes" --> N12
  N11 -- "no" --> N8
  classDef gate fill:#1d1d1f,color:#fff,stroke:#1d1d1f
  classDef agent fill:#fff3d6,stroke:#f0c46b,color:#7a4b00
  classDef done fill:#ddf3e4,stroke:#1a7f37,color:#1a7f37
```

**Sequence.** _To draw, if the task crosses the app boundary._

**Notes.** How an agent session starts and ends. The person's two interventions are the trust answer and any permission answers; both happen in the terminal.

## Screens and dialogs

### DLG-SESS-01 Start agent session { #dlg-sess-01 }

**Kind:** Sheet · **Use cases:** [UC-SESS-01](#uc-sess-01), [UC-DOC-04](docs.md#uc-doc-04), [UC-IMPL-03](implement.md#uc-impl-03), [UC-IMPL-05](implement.md#uc-impl-05), [UC-IMPL-11](implement.md#uc-impl-11), [UC-TEST-01](test.md#uc-test-01), [UC-COR-01](correct.md#uc-cor-01) · **Status:** draft

**Purpose.** Starting an agent means choosing what it does, where it runs and how far it may go, and seeing that the folder and plugin are in order before it begins.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Start agent session", id: "DLG-SESS-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("Start agent session").font(.title3).bold()
  HStack { Text("Item").frame(width: 110); IDChip(id: "#41"); Text("Add call-time grid to the CallSheet view").font(.callout) }.id("E1").callout(1, alignment: .topTrailing)
  HStack { Text("Skill").frame(width: 110); Picker("Skill", selection: "implement") { Text("implement"); Text("review"); Text("diagnose") }.labelsHidden(); Text("from the item's stage").font(.caption).foregroundStyle(.secondary) }.id("E2").callout(2, alignment: .topTrailing)
  HStack { Text("Project folder").frame(width: 110); Text("~/Projects/CallSheet/CallSheet-macOS").font(.callout).monospaced() }.id("E3").callout(3, alignment: .topTrailing)
  HStack { Text("Permission mode").frame(width: 110); Picker("Mode", selection: "Ask") { Text("Ask"); Text("Accept edits"); Text("Plan") }.labelsHidden() }.id("E4").callout(4, alignment: .topTrailing)
  HStack { Text("Model").frame(width: 110); Picker("Model", selection: "sonnet") { Text("sonnet"); Text("opus"); Text("haiku") }.labelsHidden() }.id("E5").callout(5, alignment: .topTrailing)
  HStack(spacing: 6) { Text("Trust").frame(width: 110); Icon(name: "checkmark.circle.fill").foregroundStyle("#2f9e44"); Text("Folder trusted by Claude · plugin specitout enabled").font(.callout) }.id("E6").callout(6, alignment: .topTrailing)
  Button("Review prompt…", systemImage: "doc.text").id("E7").callout(7, alignment: .top)
  HStack { Spacer(); Button("Cancel"); Button("Start").buttonStyle(.borderedProminent).id("E8").callout(8, alignment: .top) }
}
.padding(16).frame(width: 560)
```

**States.**

- state wrong plugin: none, the other, or both plugins enabled → Start is disabled and the settings change is shown (DLG-CMN-04 for the failure to read)
- state untrusted: the folder is not yet trusted → Start is allowed; the session will wait for the person (FL-SESS-01)
- state running: a session for the same item is already running → "Already running" with Show instead of Start

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Item | the issue, feature or annotation batch the work is on | read-only chip and title; none when the person starts a free session |
| Skill or agent | the plugin skills the item's stage allows | defaults to the stage's skill; changing it rewrites the prompt |
| Project folder | the project's path from the workspace | read-only; never the home folder (UC-SESS-01 X3) |
| Permission mode | ask, accept edits, plan | defaults per role (reviewer: ask, edits blocked; implementer: the person's last choice for the project); "bypass" is not offered |
| Model | the delegation models of `~/.claude/specitout.json` | defaults to the model configured for the agent |
| Trust and plugin check | `hasTrustDialogAccepted` of the folder (read only) and the project's `.claude/settings.json` | trusted and the right plugin → ticks; not trusted → "Claude will ask you in the terminal"; wrong plugin → red text with the exact settings change and Start disabled |
| Review prompt | the prompt file that will be written | opens it read-only beside the sheet |
| Start | the choices above | writes the prompt file, starts the session, closes the sheet, opens the dock on it |

</div>

**Entry and exit.**

- entry: Start agent… on an item in any app; Start agent session in the sidebar; Ask agent to draft… (UC-DOC-04)
- ⌘↩ starts; Esc closes without starting

### DLG-SESS-02 Permission request card { #dlg-sess-02 }

**Kind:** Popover · **Use cases:** [UC-SESS-03](#uc-sess-03) · **Status:** draft

**Purpose.** Only the chat transport has this card. It shows what the agent wants to run and passes on the person's choice. In a terminal session, the person answers in the terminal.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Permission request card", id: "DLG-SESS-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack(spacing: 6) { Icon(name: "lock.fill").foregroundStyle("#f08c00"); Text("Implementer asks to run a tool").font(.headline) }
  HStack { Text("Tool").frame(width: 70).foregroundStyle(.secondary); Text("Bash").font(.callout).monospaced() }.id("E1").callout(1, alignment: .topTrailing)
  Text("swift test --filter IssueQueueTests").font(.callout).monospaced().padding(8).background("#f1f3f5").cornerRadius(6).id("E2").callout(2, alignment: .topTrailing)
  Text("In ~/Projects/CallSheet/CallSheet-macOS · for issue #41").font(.caption).foregroundStyle(.secondary)
  HStack { Button("Allow once").buttonStyle(.borderedProminent); Button("Allow always"); Button("Deny") }.id("E3").callout(3, alignment: .topTrailing)
  Text("Chat transport only. In a terminal session this prompt stays in the terminal.").font(.caption).foregroundStyle(.secondary).id("E4").callout(4, alignment: .topTrailing)
}
.padding(14).frame(width: 520).border("#f08c00").cornerRadius(8)
```

**States.**

- state pending: the request waits → the card stays in the chat; the session's dot is amber
- state decided: the person chose → the card shows the choice and the time
- state expired: the session ended before the decision → the card is grayed with "Session ended"

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Tool | the tool name in the request | read-only |
| Command | the exact command or arguments in the request | read-only, monospaced; never truncated, scrolls if long |
| Decision | the person's choice | Allow once answers this request; Allow always answers it and the matching rule; Deny refuses; each is one click and nothing else is sent |
| Transport note | the session's transport | "Chat transport only"; in a terminal session this card does not exist and the prompt stays in the terminal (UXR-SESS-001) |

</div>

**Entry and exit.**

- entry: shown inline in a chat session's transcript when the agent asks for a permission
- Return is not bound to any button; the person must choose

### SCR-SESS-01 Agent dock { #scr-sess-01 }

**Kind:** Pane · **Use cases:** [UC-SESS-01](#uc-sess-01), [UC-SESS-02](#uc-sess-02), [UC-SESS-03](#uc-sess-03), [UC-SESS-04](#uc-sess-04), [UC-SESS-05](#uc-sess-05), [UC-SESS-06](#uc-sess-06), [UC-DOC-04](docs.md#uc-doc-04), [UC-DEF-01](define.md#uc-def-01), [UC-SPEC-02](specify.md#uc-spec-02), [UC-IMPL-03](implement.md#uc-impl-03), [UC-IMPL-05](implement.md#uc-impl-05), [UC-VIBE-02](vibe.md#uc-vibe-02), [UC-VIBE-04](vibe.md#uc-vibe-04) · **Status:** draft

**Purpose.** The dock is where an agent is worked with. It holds one tab per session of the workspace, so a session started in one app can be picked up in another. It replaces the single terminal drawer of the first design.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Agent dock", id: "SCR-SESS-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 0) {
  HStack(spacing: 6) {
    HStack(spacing: 5) { Circle().fill("#2f9e44").frame(width: 8, height: 8); Text("Implementer · #41").font(.caption) }.padding(.horizontal, 8).padding(.vertical, 3).border("#2f9e44").cornerRadius(5)
    HStack(spacing: 5) { Circle().fill("#f08c00").frame(width: 8, height: 8); Text("Run · ShotList").font(.caption).bold() }.padding(.horizontal, 8).padding(.vertical, 3).background("#fff4e0").border("#f08c00").cornerRadius(5)
    HStack(spacing: 5) { Circle().fill("#adb5bd").frame(width: 8, height: 8); Text("Reviewer · F-12").font(.caption) }.padding(.horizontal, 8).padding(.vertical, 3).border(.separator).cornerRadius(5)
    HStack(spacing: 5) { Circle().fill("#e03131").frame(width: 8, height: 8); Text("Spec author · F-14").font(.caption) }.padding(.horizontal, 8).padding(.vertical, 3).border(.separator).cornerRadius(5)
    Button("New session", systemImage: "plus")
    Spacer()
    Text("⌃`").font(.caption).foregroundStyle(.secondary)
  }
  .padding(6)
  .id("E1").callout(1, alignment: .topTrailing)
  Divider()
  HStack(spacing: 8) {
    Text("Run · ShotList").font(.headline)
    IDChip(id: "#12")
    Text("ShotList-Prototype").font(.caption).foregroundStyle(.secondary)
    Text("opus").font(.caption).foregroundStyle(.secondary)
    Text("elapsed 18 min").font(.caption).foregroundStyle(.secondary)
    Text("84k tokens · $1.42").font(.caption).foregroundStyle(.secondary)
    Spacer()
    Button("Stop", systemImage: "stop.fill")
  }
  .padding(8)
  .id("E2").callout(2, alignment: .topTrailing)
  HStack(spacing: 8) {
    Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00")
    Text("Waiting for you. Claude asks for permission to run a command; answer in the terminal below.").font(.callout)
    Spacer()
  }
  .padding(8).background("#fff4e0")
  .id("E4").callout(4, alignment: .topTrailing)
  TerminalPane(lines: ["⏺ vio run play --issue 12", "  Do you want to run this command?", "  │ vio commit 12 --summary \"Add shot grid\"", "  ❯ 1. Yes   2. Yes, and don't ask again   3. No", "", "  (answer here — the app never types into this prompt)"])
    .id("E3").callout(3, alignment: .topTrailing)
}
.frame(width: 900)
```

**States.**

- state empty: no sessions → "No agents running" with Start agent…
- state waiting: a session is waiting for the person → its tab flashes, the banner shows (UC-SESS-03)
- state estimated: hooks are not reporting → its dot is hollow and the header says "state estimated from output"
- state ended: the process exited → the tab keeps the transcript read-only with the result line and Restart…
- state trust pending: the folder is not trusted → "Waiting for you to answer Claude's trust question in the terminal"; no prompt is sent to it
- state stalled: working but silent for the stall time → warning mark and "no activity for 12 min"

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Session tabs | one tab per session of the workspace, from the core's session registry | a dot per tab: working green, waiting for you amber and flashing, idle gray, failed red; hollow when the state is estimated; Show/⌃` toggles the dock; ⌘1…⌘9 with ⌃ selects a tab; a tab of an ended session shows "Ended" |
| Session header | project, issue chip, model, elapsed, tokens and cost of the selected session | Stop ends the session after a confirmation when it is working (UC-SESS-05); a click on the issue chip opens the item; cost appears only when pricing is configured |
| Terminal | the agent's own terminal, `claude` running in the project folder | all keyboard input goes to the process; the app sends nothing but the person's typing; prompts of trust and permission stay here |
| Waiting banner | the session's hook state | shown only while the state is waiting: "Waiting for you. Answer in the terminal below" (or trust, or question); clears when the session works again |
| New session | the project of the current view | opens Start agent session (DLG-SESS-01) |

</div>

**Entry and exit.**

- entry: ⌃` from any view of any app; Agents in the sidebar; a click on a waiting row of the inbox (SCR-SHELL-06)
- A tab is selected by click or ⌃⌘ + number; ⌘W closes a tab: an idle or ended session closes, a working one asks (UC-SESS-05)
- Dragging the divider resizes the dock; its height and open state are remembered per app
- Clicking Show in Agents (SCR-SESS-02) opens the dock on that session

### SCR-SESS-02 Agents and session detail { #scr-sess-02 }

**Kind:** View · **Use cases:** [UC-SESS-02](#uc-sess-02), [UC-SESS-04](#uc-sess-04), [UC-SESS-05](#uc-sess-05), [UC-SESS-06](#uc-sess-06), [UC-IMPL-03](implement.md#uc-impl-03), [UC-IMPL-04](implement.md#uc-impl-04), [UC-IMPL-05](implement.md#uc-impl-05), [UC-IMPL-12](implement.md#uc-impl-12) · **Status:** draft

**Purpose.** The list of all agent sessions of the workspace across apps. It answers who works, who waits for me and what each has used. It replaces the sessions page of the first design.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Agents and session detail — SpecItOut", id: "SCR-SESS-02", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Solo", selection: "Agents") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Agents in this workspace").font(.title2); Spacer(); Picker("State", selection: "All") { Text("All"); Text("Waiting for you"); Text("Working") }.pickerStyle(.segmented); Button("Start agent…", systemImage: "plus").buttonStyle(.borderedProminent) }
    Table {
      TableRow { Text("State").bold(); Text("App").bold(); Text("Project").bold(); Text("Task").bold(); Text("Since").bold(); Text("Tokens").bold() }
      TableRow { SessionRow(name: "Waiting", state: "waiting"); Text("VibeItOut"); Text("ShotList-Prototype"); Text("Run · #12 shot grid"); Text("2 min"); Text("84k") }
      TableRow { SessionRow(name: "Working", state: "working"); Text("BuildItOut"); Text("CallSheet-macOS"); Text("Implementer · #41"); Text("18 min"); Text("212k") }
      TableRow { SessionRow(name: "Idle", state: "idle"); Text("SpecItOut"); Text("CallSheet Definition"); Text("Reviewer · F-12"); Text("6 min"); Text("31k") }
      TableRow { SessionRow(name: "Failed", state: "failed"); Text("SpecItOut"); Text("CallSheet-Spec"); Text("Spec author · F-14"); Text("1 h"); Text("57k") }
    }
    .id("E1").callout(1, alignment: .topTrailing)
    HStack { Button("Show", systemImage: "arrow.right").buttonStyle(.borderedProminent); Button("Stop", systemImage: "stop.fill"); Button("Transcript", systemImage: "doc.text"); Spacer(); Text("Hosted by VibeItOut · started 14:02 · hooks reporting").font(.caption).foregroundStyle(.secondary) }
    .id("E3").callout(3, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) {
    Text("Run · #12 shot grid").font(.headline)
    HStack { IDChip(id: "#12"); Pill(text: "waiting for you", tint: "#f08c00") }
    Text("Last events").font(.subheadline)
    Text("14:19 PreToolUse Bash vio commit 12").font(.caption).monospaced()
    Text("14:19 Notification permission_prompt").font(.caption).monospaced()
    Text("Model opus · 84k tokens · $1.42").font(.caption).foregroundStyle(.secondary)
  }
  .padding(10).frame(width: 300).id("E2").callout(2, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Run · ShotList", "Implementer · #41"], lines: ["⏺ Waiting for permission to run: vio commit 12 …"])
}
```

**States.**

- state empty: no sessions → "No agents running" with Start agent…
- state estimated: hooks are not reporting for a row → its dot is hollow, "estimated"
- state host gone: the app that hosts a session quit while it keeps running → the row says "Running without a window" (UXQ-2)
- state stale: the registry cannot be read → banner naming the failed command with Retry and Show log (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Sessions table | every session of the workspace, from every app and project | columns state, app, project, task, since, tokens; sortable; a waiting row flashes; rows from another app show the app that hosts it |
| Session inspector | the selected session's last hook events, model, tokens and cost, transcript path | read-only; events are the hook reports, not screen text |
| Actions | the selected session | Show attaches the dock to it (UC-SESS-04); Stop ends it after a confirmation (UC-SESS-05); Transcript opens it read-only (UC-SESS-06) |
| State filter | the four states and "Waiting for you" | narrows the table; "Waiting for you" is remembered with the acting role |

</div>

**Entry and exit.**

- entry: Agents in the sidebar (⌥⌘G); "Agents" in the Library of SpecItOut; Show in Agents from the dock
- Return or double-click on a row is Show
- Delete is Stop; it always asks first

## UX requirements

### UXR-SESS-001 The app never answers a trust or permission prompt { #uxr-sess-001 }

Claude's trust and permission prompts are the person's decisions. This applies to every app that hosts a session.

| | Statement |
|---|---|
| C1 | The app MUST NOT send keystrokes or any input to a session that is at a trust or permission prompt, except what the person types. |
| C2 | The app MUST hold a prompt file until the session is ready for input and the folder is trusted; it MUST NOT answer a trust question by writing to `~/.claude.json`. |
| C3 | Permission requests of a chat session MUST be shown as a card with tool and exact command; the card's buttons MUST be the only way the app answers one. |
| C4 | A session in a terminal MUST keep its prompts visible in the terminal; the app MUST NOT hide them behind its own control. |
| V1 | A test with a fake session at a permission prompt: after the waiting signal, the app has written no byte to the session until the person types. |
| V2 | Review of the code: no path writes to a session's input except typed input, the prompt-file pointer after readiness, and card decisions. |

### UXR-SESS-002 Activity comes from hooks { #uxr-sess-002 }

The previous apps both inferred state from text on the screen at first; hooks are exact.

| | Statement |
|---|---|
| C1 | A session's state MUST come from the agent's hook reports (session start, prompt submit, tool use, notification, stop, session end). |
| C2 | Output scraping MAY be used only when hooks are not reporting, and the state it yields MUST be marked "estimated" wherever shown. |
| C3 | The app MUST pass hooks through a per-session settings file; it MUST NOT edit the person's global Claude settings. |
| C4 | A state MUST NOT be shown as working if no hook report arrived for the stall time; it MUST be shown as stalled. |
| V1 | A session with hooks shows a solid dot; with the hook file removed, the dot becomes hollow and "estimated". |
| V2 | The user's `~/.claude/settings.json` is byte-identical before and after a session. |

### UXR-SESS-003 Sessions survive switching view, project and app { #uxr-sess-003 }

A session is a thing in the workspace, as a document is in a file system.

| | Statement |
|---|---|
| C1 | A session MUST be owned by the core's registry, not by a view or a window; leaving a view, project or app MUST NOT end it. |
| C2 | Every app MUST list every running session of the workspace and attach to it with its scrollback. |
| C3 | Quitting the last app while sessions run MUST ask; whether sessions can continue without a window is UXQ-2. |
| C4 | A session MUST NOT start in the home folder or the documents folder; it starts in the project folder, or `~/.specitout`. |
| V1 | Start a session in one app, switch view, project, then open a second app: the same session shows with its history. |
| V2 | Quit with a working session: the app asks before ending it. |
