# Window and shell

**App:** Shared kit · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-SHELL-01 Open a second window on another context { #uc-shell-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-SHELL-01](#scr-shell-01), [DLG-SHELL-03](#dlg-shell-03) | — |

**Serves.** [F-SHELL-2](../definition/features/shell.md#f-shell-2-several-windows) · **Satisfies.** F-SHELL-2.AC1, F-SHELL-2.AC2, F-SHELL-2.AC3

**Goal.** Keep two pieces of work open side by side, each with its own context and role.

**Preconditions.**

1. A workspace is open in one window.

**Trigger.** The person chooses File ▸ New Window (⌃⌘N), or "Open in New Window" on a project, an item or a search result.

**Main success scenario.**

1. A new window opens on the same workspace at the Inbox, or on the chosen item (SCR-SHELL-01).
2. The person changes the context with the workspace and project menu (DLG-SHELL-03), the view or the acting role; the first window does not change.
3. The person decides something in one window; the other window's inbox updates.

**Alternatives and exceptions.**

- **1a** the person chooses a different workspace → the window opens on it; the two workspaces stay independent.

**Postconditions and record.** Each window's context, view and role are remembered and restored at the next launch.

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** Open a second terminal in another project folder.

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows



## Screens and dialogs

### DLG-SHELL-01 Quick open and search { #dlg-shell-01 }

**Kind:** Popover · **Use cases:** [UC-NAV-03](navigation.md#uc-nav-03), [UC-NAV-04](navigation.md#uc-nav-04) · **Status:** draft

**Purpose.** One place for "get me to that": an ID, a name, or some words.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Quick open and search", id: "DLG-SHELL-01", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack { SearchField("Open or search…").id("E1").callout(1, alignment: .topTrailing); Button("All projects", systemImage: "chevron.up.down").id("E2").callout(2, alignment: .top) }
  HStack(alignment: .top, spacing: 0) {
    VStack(alignment: .leading, spacing: 6) {
      Text("ITEMS").font(.caption).foregroundStyle(.secondary)
      List {
        Row("R-CAL-004 · Call times rounding", subtitle: "CallSheet-Spec · requirement").selected()
        Row("F-12 · Call times per department", subtitle: "CallSheet definition · feature")
      }
      Text("ISSUES").font(.caption).foregroundStyle(.secondary)
      List {
        Row("#41 · Round call times to 5 minutes", subtitle: "CallSheet-macOS · implemented", detail: "Opens in BuildItOut")
      }
    }.frame(width: 380).id("E3").callout(3, alignment: .topTrailing)
    Divider()
    VStack(alignment: .leading, spacing: 4) {
      IDChip(id: "R-CAL-004")
      Text("Call times are rounded to the nearest five minutes.").font(.caption)
      Pill(text: "applied", tint: "#2f9e44")
    }.padding(10).frame(width: 240).id("E4").callout(4, alignment: .topTrailing)
  }
  Text("↩ open   ⌥↩ new window   ⎋ close").font(.caption).foregroundStyle(.secondary)
}
.padding(12).frame(width: 680)
```

**States.**

- state empty query: nothing typed → the last searches and the open items of the sittings
- state no match: nothing found → "No result for 'term'", the scopes searched and an offer to widen
- state unresolved ID: a well-formed ID that names nothing → "No item with this ID" and the projects searched
- state partial: a source could not be read → results from the others and a line naming the failed command (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Field | one text field: an ID, a title, words, or a command | results update while typing; a scope token (`in:CallSheet-Spec`, `type:issue`) narrows |
| Scope | the projects searched, defaulting to every project of the workspace | a pop-up; the scope in use is always visible in the field row |
| Results | items, issues, pages, notes, commands, each with ID chip, title, snippet and project | grouped; ↑ and ↓ select; Return opens; ⌥Return opens in a new window; a result owned by another app says "Opens in BuildItOut" |
| Preview | the selected result's first lines and status | read-only; shown beside the list when there is room |

</div>

**Entry and exit.**

- entry: ⌘K from anywhere in any app; Services ▸ Look up in SpecItOut with text selected elsewhere; the chip menu's Open
- Esc closes without opening; a pasted citation (`CallSheet-Spec:R-CAL-004`) goes to the item at once

### DLG-SHELL-02 Acting as menu { #dlg-shell-02 }

**Kind:** Popover · **Use cases:** [UC-NAV-01](navigation.md#uc-nav-01) · **Status:** draft

**Purpose.** The role is a focus, not a permission: the person can only choose roles they hold, and what they decide is recorded in that role.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Acting as", id: "DLG-SHELL-02", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  Text("Acting as in CallSheet-Definition").font(.caption).foregroundStyle(.secondary)
  List {
    Row("✓ Product Owner", subtitle: "Define gate, acceptance, go or no-go", detail: "3").selected()
    Row("Reviewer", subtitle: "Review gate", detail: "1")
    Row("Spec Maintainer", subtitle: "Specify", detail: "0")
  }.id("E1").callout(1, alignment: .topTrailing)
  Divider()
  Row("All my roles", subtitle: "4 decisions, each marked with its role").id("E2").callout(2, alignment: .topTrailing)
  Text("Changing the role changes the Inbox, the default view and the decision controls. Your decisions are recorded in this role.").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
}
.padding(12).frame(width: 380)
```

**States.**

- state one role: the person holds one role → there is no menu; the toolbar shows the role as text
- state unreadable: roles cannot be read → the last known roles and a line naming the failed command (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Roles | the roles the person holds in this project (from the project's roles), each with the number of decisions waiting on it | a checked list; choosing one makes it the acting role of this window |
| All my roles | an entry that lists decisions of every held role in the Inbox, each row naming its role | the acting role stays the last chosen one for decisions it did not own |
| Role note | one line saying what the role owns (for example the Define gate and acceptance) and what the window will change | read-only |

</div>

**Entry and exit.**

- entry: the toolbar's Acting as control (SCR-SHELL-01), or Go ▸ Acting as (⌥⌘R)
- ↑ and ↓ and Return choose; Esc closes; the window then opens the role's default place (APP-8)

### DLG-SHELL-03 Workspace and project context menu { #dlg-shell-03 }

**Kind:** Popover · **Use cases:** [UC-SHELL-01](#uc-shell-01), [UC-SET-04](setup.md#uc-set-04) · **Status:** draft

**Purpose.** The window's context is a workspace and a project. Changing it never changes another window, and each context remembers where the person was.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Workspace and project", id: "DLG-SHELL-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  Text("WORKSPACES").font(.caption).foregroundStyle(.secondary)
  List {
    Row("✓ CallSheet", subtitle: "~/Projects/CallSheet", detail: "5").selected()
    Row("Side projects", subtitle: "~/Projects/Side", detail: "2")
  }.id("E1").callout(1, alignment: .topTrailing)
  Text("PROJECTS IN CALLSHEET").font(.caption).foregroundStyle(.secondary)
  List {
    Row("CallSheet-Definition", subtitle: "definition 0.4.0", detail: "1")
    Row("CallSheet-Spec", subtitle: "specification 1.2.0")
    Row("CallSheet-macOS", subtitle: "implementation · pin 1.2.0", detail: "Open in BuildItOut")
    Row("ShotList-Prototype", subtitle: "prototype", detail: "Open in VibeItOut")
  }.id("E2").callout(2, alignment: .topTrailing)
  Divider()
  VStack(alignment: .leading, spacing: 4) { Text("Open in New Window"); Text("Add Projects…"); Text("Manage Workspaces…") }.id("E3").callout(3, alignment: .topTrailing)
}
.padding(12).frame(width: 420)
```

**States.**

- state one workspace: only one exists → the list shows it as plain text with the actions below
- state missing project: a project's folder is gone → the row shows "Not found" and Fix setup (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Workspaces | every workspace on this machine, the current one checked, each with the number of decisions waiting | choosing one switches this window to it at the place last held there (UXR-SHELL-002) |
| Projects | the projects of the current workspace by kind: definition, design, specification, implementation, prototype | choosing one sets the window's project context; projects this app does not work on are dimmed with "Open in <App>" |
| Window actions | Open in New Window, Add Projects…, Manage Workspaces… | Open in New Window opens another window on the choice (UC-SHELL-01); the other two open the setup window (SCR-SET-01) |

</div>

**Entry and exit.**

- entry: the context control in the toolbar (SCR-SHELL-01), or Go ▸ Workspace and Project (⌥⌘K)
- typing filters the lists; Return chooses; ⌥Return chooses in a new window

### DLG-SHELL-04 Re-entry note { #dlg-shell-04 }

**Kind:** Sheet · **Use cases:** [UC-NAV-05](navigation.md#uc-nav-05) · **Status:** draft

**Purpose.** The note is what the next sitting, a colleague or an agent reads first. It is short on purpose.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Re-entry note", id: "DLG-SHELL-04", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("End sitting · CallSheet").font(.title3)
  Text("Last note, ben, Tuesday: F-12 waits on the rounding decision; #41 passing; ask ana about time zones.").font(.caption).foregroundStyle(.secondary).id("E1").callout(1, alignment: .topTrailing)
  Form {
    TextEditor(text: "F-12 approved. #41 implemented, review report generated.").frame(height: 50).id("E2").callout(2, alignment: .topTrailing)
    TextEditor(text: "Approve #41 review. Answer #57 (time zone). Start F-14 design.").frame(height: 50).id("E3").callout(3, alignment: .topTrailing)
    TextEditor(text: "Does F-14 need paper output? Ask the production office.").frame(height: 50).id("E4").callout(4, alignment: .topTrailing)
  }
  Text("Still running after you leave: Implementer · #43").font(.caption).id("E5").callout(5, alignment: .topTrailing)
  HStack { Button("Draft with agent", systemImage: "sparkles").id("E6").callout(6, alignment: .top); Spacer(); Button("Cancel"); Button("Save").buttonStyle(.borderedProminent).id("E7").callout(7, alignment: .top) }
}
.padding(16).frame(width: 560)
```

**States.**

- state starting: a previous note exists → E1 shown and Continue offered
- state ending: End Sitting (⇧⌘E) → E2…E4 editable, E6 and E7 offered
- state drafting: the agent is working → fields locked, "Drafting…" with Stop
- state draft failed: the session failed → the person's text is kept and a line names the failed command (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Last note | the note left at the end of the previous sitting: where things stood, what was next, open questions, with its date and author | read-only when opening; editable when ending |
| Where things stand | text | free text of a few lines; kept with the project's knowledge |
| What is next | text | free text; each line may hold an ID chip |
| Open questions | text | free text; a line starting with a chip becomes a link |
| Agents still running | the sessions that will go on after the sitting | read-only list; shown only when sessions exist |
| Draft with agent | a short agent session that reads the day's activity and writes a proposal into the three fields | the proposal is shown for editing and is kept only after Save (UXD-7) |
| Save | the primary action when ending a sitting; Continue when starting | records the note; closes the sheet |

</div>

**Entry and exit.**

- entry: opening a workspace shows it once per sitting; Session ▸ End Sitting (⇧⌘E) or closing the last window of the workspace
- ⌘↩ saves or continues; Esc dismisses without saving and asks nothing

### DLG-SHELL-05 New issue { #dlg-shell-05 }

**Kind:** Sheet · **Use cases:** [UC-NAV-09](navigation.md#uc-nav-09) · **Status:** draft

**Purpose.** Filing is the same from every app: say what you noticed, and let intake choose where it goes.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "New issue", id: "DLG-SHELL-05", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  Text("New issue").font(.title3)
  Form {
    Picker("Project", selection: "CallSheet-Spec") { Text("CallSheet-Spec"); Text("CallSheet-macOS") }.id("E1").callout(1, alignment: .topTrailing)
    Picker("Type", selection: "Question") { Text("Question"); Text("Defect"); Text("Need") }.id("E2").callout(2, alignment: .topTrailing)
    TextField("Title", text: "R-CAL-004 does not say what happens at midnight").id("E3").callout(3, alignment: .topTrailing)
    TextEditor(text: "Does a call time after 23:55 round to 00:00 of the next day?")
  }
  HStack(alignment: .top, spacing: 6) { Icon("doc.text"); Text("\"Call times are rounded to the nearest five minutes.\"  CallSheet-Spec · R-CAL-004").font(.caption) }.id("E4").callout(4, alignment: .topTrailing)
  HStack { Text("Intake: an unclear passage belongs to CallSheet-Spec").font(.caption); Spacer(); Button("Check where it belongs") }.id("E5").callout(5, alignment: .topTrailing)
  HStack { Spacer(); Button("Cancel"); Button("File").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .top) }
}
.padding(16).frame(width: 560)
```

**States.**

- state draft: the person types → the draft is kept; it returns after quitting
- state redirected: intake proposes another project → the sheet shows both and the reason
- state failed: filing failed → the draft stays and a line names the failed command (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Project | the project the issue is filed in, defaulting from the context | a pop-up of every project of the workspace; changing it changes the types offered |
| Type | the issue types the project accepts (need, defect, question, task, spike) | a pop-up; types the project cannot take are not offered |
| Title and description | text | the title is required; the description accepts chips and Markdown |
| Quotation | the selected text or annotation the issue starts from, with its source reference | read-only; shown only when the issue began from a selection (PAT-6) |
| Where it belongs | intake's proposal: a need goes to Define, a defect to Implement, an unclear passage to the repository that owns it | Check where it belongs runs intake; the person may keep or change the proposal |
| File | the primary action | files the issue and shows its ID chip with Withdraw for ten minutes; disabled until title and project are set |

</div>

**Entry and exit.**

- entry: File ▸ New Issue (⇧⌘N) anywhere; "File issue" on a text selection, an annotation (SCR-DOC-01) or a failure
- ⌘↩ files; Esc keeps the draft and closes

### SCR-SHELL-01 Main window { #scr-shell-01 }

**Kind:** Window · **Use cases:** [UC-SHELL-01](#uc-shell-01), [UC-NAV-01](navigation.md#uc-nav-01), [UC-NAV-11](navigation.md#uc-nav-11), [UC-SESS-02](sessions.md#uc-sess-02), [UC-SET-04](setup.md#uc-set-04) · **Status:** draft

**Purpose.** The one window every app of the suite uses. The apps differ in their views, never in the sidebar, the toolbar, the inspector or the dock.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Main window — SpecItOut", id: "SCR-SHELL-01", device: .desktop, chrome: "macos")

struct AnatomyWindow: View {
  @ViewBuilder var content: some View
  @ViewBuilder var inspector: some View
  @ViewBuilder var terminal: some View
  var body: some View {
    NavigationSplitView {
      WorkspaceSidebar(selection: "Inbox", inbox: 3).id("E1").callout(1, alignment: .topTrailing)
    } detail: {
      VStack(alignment: .leading, spacing: 0) {
        Toolbar {
          Text("SpecItOut").font(.headline)
          Button("CallSheet ▸ CallSheet-Definition", systemImage: "folder").id("E2").callout(2, alignment: .top)
          Spacer()
          Picker("View", selection: "Define") { ForEach(["Define", "Specify", "Release", "Trace"]) { v in Text(v) } }.pickerStyle(.segmented).id("E3").callout(3, alignment: .topTrailing)
          Spacer()
          Button("Acting as Product Owner", systemImage: "person.crop.circle").id("E4").callout(4, alignment: .top)
          ControlGroup { Button("Search", systemImage: "magnifyingglass"); Button("Inspector", systemImage: "panel.left") }.id("E5").callout(5, alignment: .topTrailing)
        }
        HStack(alignment: .top, spacing: 0) {
          VStack(alignment: .leading, spacing: 0) { content }.frame(maxWidth: .infinity, maxHeight: .infinity).id("E6").callout(6, alignment: .topTrailing)
          inspector.id("E7").callout(7, alignment: .topTrailing)
        }
        .frame(maxHeight: .infinity)
        Divider()
        VStack(alignment: .leading, spacing: 0) { terminal }.frame(height: 170).id("E8").callout(8, alignment: .topTrailing)
      }
    }
    .frame(width: 1280, height: 800)
  }
}

AnatomyWindow() content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Define").font(.caption).foregroundStyle(.secondary); Text("›").font(.caption); Text("Board").font(.caption); Spacer(); Button("New feature…").buttonStyle(.borderedProminent) }
    HStack(alignment: .top, spacing: 10) {
      VStack(alignment: .leading, spacing: 6) { Text("New").font(.headline); Row("F-14 · Paper call sheets", subtitle: "proposed"); Row("F-15 · Offline mode", subtitle: "proposed") }.frame(width: 220)
      VStack(alignment: .leading, spacing: 6) { Text("Defined").font(.headline); Row("F-12 · Call times per department", subtitle: "defined 2 days ago") }.frame(width: 220)
      VStack(alignment: .leading, spacing: 6) { Text("Designing").font(.headline); Row("F-11 · Crew roster import", subtitle: "design 0.3.1") }.frame(width: 220)
    }
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("F-12 · Call times per department").font(.headline)
    HStack { Pill(text: "defined", tint: "#7048e8"); IDChip(id: "F-12") }
    Divider()
    Text("Trace").font(.subheadline)
    HStack { IDChip(id: "UC-DEF-05"); IDChip(id: "R-CAL-004"); IDChip(id: "#41") }
    Divider()
    Text("Decisions").font(.subheadline)
    Text("Approved by ana as Product Owner · 2 days ago").font(.caption)
  }
  .padding(10).frame(width: 300)
} terminal: {
  AgentDock()
}
```

**States.**

- state compact: width 960 to 1279 points → sidebar and content show; the inspector opens over the content when its toggle or an item's Decide… is used
- state narrow: width under 960 points → the sidebar collapses to its toggle in the toolbar; the minimum window is 800 by 560 points (UXR-SHELL-001)
- state no workspace: first launch or all workspaces closed → the Welcome window (SCR-SET-01) instead of this window
- state refresh failed: a project could not be read → a banner under the toolbar names the failed command with Retry and Show log (DLG-CMN-04); the rest of the window stays usable
- state read-only app view: the item belongs to an app that is not installed → the content shows the item read-only with the terminal command that does the work (UC-NAV-11)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Sidebar | the workspace: Inbox, Activity, products with their tiers, prototypes, agents, library (SCR-SHELL-02) | selecting a row changes the content; a badge counts decisions waiting; collapses below 960 points; ⌃⌘S toggles |
| Context menu | the workspace and project this window is about, for example CallSheet ▸ CallSheet-macOS | opens the workspace and project menu (DLG-SHELL-03); per window |
| View picker | the views of this app (SpecItOut: Define, Specify, Release, Trace; each app lists its own, APP-1…5) | segmented; ⌘1…⌘8; remembers the last view per project |
| Acting as | the person's role in this project | opens the Acting as menu (DLG-SHELL-02); shown as plain text when the person holds one role |
| Search and inspector toggle | quick open and search; the inspector toggle | ⌘K opens DLG-SHELL-01; ⌥⌘I shows or hides the inspector |
| Content | the selected view of this app, with a breadcrumb and at most one primary action (UXR-GEN-009) | the Inbox is the home view; each view is designed by its area |
| Inspector | the selected item's status, trace and decisions (SCR-SHELL-04) | read-only; overlays the content between 960 and 1279 points |
| Agent dock | one tab per agent session of the workspace (SCR-SESS-01) | hidden until a session exists; ⌃` shows or hides; resizable |

</div>

**Entry and exit.**

- entry: opening any app of the suite, or ⌃⌘N for another window (UC-SHELL-01); the window opens on the workspace last used, at the Inbox on first launch and otherwise where it ended (PAT-7)
- ⌘R refreshes every project of the workspace; ⌘[ and ⌘] move back and forward through views and items
- ⇧⌘I opens the Inbox (SCR-SHELL-06); ⌃` toggles the agent dock; ⌥⌘I toggles the inspector
- chips in any content open their item; ⌘-click opens the trace (SCR-TRC-01)

### SCR-SHELL-02 Sidebar { #scr-shell-02 }

**Kind:** Pane · **Use cases:** [UC-SET-04](setup.md#uc-set-04) · **Status:** draft

**Purpose.** The sidebar is the same in every app of the suite. It shows the whole workspace; each app dims what it does not work on and offers to open it in the app that does.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Sidebar", id: "SCR-SHELL-02", device: .fit, chrome: "none")

HStack(alignment: .top, spacing: 32) {
  List(selection: "Inbox") {
    Section("Workspace") {
      Label("Inbox", systemImage: "tray").badge(3).id("E1").callout(1)
      Label("Activity", systemImage: "bell").badge(4).id("E2").callout(2)
    }
    Section("Products") {
      Label("CallSheet", systemImage: "shippingbox").id("E3").callout(3)
      Label("  Definition 0.4.0", systemImage: "doc.text").badge(1)
      Label("  Design 0.3.1", systemImage: "square.on.square")
      Label("  Specification 1.2.0", systemImage: "list.bullet.rectangle")
      Label("  CallSheet-macOS · pin 1.2.0", systemImage: "hammer").badge(2)
    }
    Section("Prototypes") {
      Label("ShotList-Prototype", systemImage: "bolt.horizontal").badge(1).id("E4").callout(4)
      Label("RunOfShow-Prototype", systemImage: "bolt.horizontal")
    }
    Section("Agents") {
      SessionRow(name: "Implementer · working", task: "#41", state: "working").id("E5").callout(5)
      SessionRow(name: "Run · waiting for you", task: "needs answer", state: "waiting")
      SessionRow(name: "Reviewer · idle", task: "", state: "idle")
    }
    Section("Library") {
      Label("Docs", systemImage: "book").id("E6").callout(6)
      Label("Vault", systemImage: "lightbulb")
      Label("Reports", systemImage: "chart.bar")
    }
  }
  .listStyle(.sidebar)
  .frame(width: 280)
  VStack(alignment: .leading, spacing: 8) {
    Text("In BuildItOut the same sidebar dims what the app does not work on").font(.caption).foregroundStyle(.secondary)
    List {
      Section("Products") {
        Label("CallSheet-macOS", systemImage: "hammer").badge(2)
      }
      Section("Prototypes") {
        Label("ShotList-Prototype · Open in VibeItOut", systemImage: "bolt.horizontal").foregroundStyle(.secondary)
      }
    }
    .listStyle(.sidebar)
  }
  .frame(width: 300)
}
.padding(12)
```

**States.**

- state empty workspace: no projects → one row, "Add projects…", opening the setup window (SCR-SET-01)
- state not applicable: this app does not work on a project's kind (BuildItOut and a prototype, VibeItOut and a product) → the row is shown dimmed and its context menu offers Open in <App> (UC-NAV-11)
- state collapsed: window narrower than 960 points → the sidebar is hidden and opens as a popover from the toolbar

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Inbox | the number of decisions waiting on the acting role, in all projects of the workspace | row with a badge; selecting opens the Inbox (SCR-SHELL-06); ⇧⌘I |
| Activity | what the agents and other people did lately across the workspace, newest first | selecting opens the activity view; unread count as a badge |
| Products | each product of the workspace with its tiers: Definition, Design, Specification and the Implementations, each with its version, or its pin for an implementation | disclosure rows; a badge counts decisions waiting in that project; selecting sets the window's project context (UC-SET-04) |
| Prototypes | each VibeItOut project of the workspace | rows with a badge for questions waiting; selecting sets the context; a prototype is never shown under a product |
| Agents | every running agent session of the workspace: state dot, name and task | click attaches the session in the dock (SCR-SESS-01); a session waiting for a person flashes amber and counts in the Inbox; double-click opens SCR-SESS-02 |
| Library | Docs, Vault, Reports | selecting opens the documentation viewer (SCR-DOC-01), the vault and the reports; apps that do not own one show it read-only or open the owning app (UC-NAV-11) |

</div>

**Entry and exit.**

- entry: always visible in the main window (SCR-SHELL-01); ⌃⌘S hides or shows it
- right-click on a project offers Open in New Window (UC-SHELL-01), Reveal in Finder, Open in Terminal and Copy path
- ⌘1…⌘8 change the view of the selected project, not the selection in the sidebar

### SCR-SHELL-03 Sidebar: Items { #scr-shell-03 }

**Kind:** Pane · **Use cases:** [UC-NAV-03](navigation.md#uc-nav-03) · **Status:** stub

**Purpose.** A tree of the selected project's items, for browsing when the ID is not known. Not drawn yet.

**Mockup.** _To draw._

**States.**

- state empty: the project has no items yet → "No items" and the command that creates the first

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Item tree | the features, requirements, screens and pages of the selected project, grouped by page | selecting an item opens it in the content; chips as in PAT-4 |

</div>

**Entry and exit.**

- entry: the Items tab at the top of the sidebar's lower pane; ⌘K finds items without it

### SCR-SHELL-04 Inspector: trace and decisions { #scr-shell-04 }

**Kind:** Pane · **Use cases:** [UC-NAV-02](navigation.md#uc-nav-02), [UC-GATE-01](dialogs.md#uc-gate-01) · **Status:** draft

**Purpose.** The inspector answers three questions about the item in front of the person: where it stands, what it connects to, and who decided what.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inspector: trace and decisions", id: "SCR-SHELL-04", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 10) {
  HStack { IDChip(id: "F-12"); Text("Call times per department").font(.headline) }
  HStack(spacing: 6) { Pill(text: "ready", tint: "#f08c00"); Pill(text: "1 suspect", tint: "#e8590c") }.id("E1").callout(1, alignment: .topTrailing)
  Divider()
  VStack(alignment: .leading, spacing: 4) {
    Text("Trace").font(.subheadline)
    HStack(spacing: 4) { Text("Upstream").font(.caption).foregroundStyle(.secondary); IDChip(id: "SRC-2") }
    HStack(spacing: 4) { Text("Downstream").font(.caption).foregroundStyle(.secondary); IDChip(id: "UC-DEF-05"); IDChip(id: "R-CAL-004"); IDChip(id: "#41") }
    Text("AC3 has no covering test").font(.caption).foregroundStyle("#e8590c")
  }.id("E2").callout(2, alignment: .topTrailing)
  Divider()
  VStack(alignment: .leading, spacing: 4) {
    Text("Decisions").font(.subheadline)
    Text("Request changes · ben as Product Owner · 5 days ago").font(.caption)
    Text("Resubmitted by agent definition-author · 4 days ago").font(.caption)
  }.id("E3").callout(3, alignment: .topTrailing)
  Divider()
  VStack(alignment: .leading, spacing: 4) {
    Text("Evidence").font(.subheadline)
    Text("Review report · 4 checks passed").font(.caption)
    Button("Diff against 0.4.0  ⌘D", systemImage: "plus.forwardslash.minus")
  }.id("E4").callout(4, alignment: .topTrailing)
  Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E5").callout(5, alignment: .top)
}
.padding(12).frame(width: 320)
```

**States.**

- state no selection: nothing selected → "Select an item" and the number of decisions waiting
- state loading: trace or decisions are being read → skeleton rows; the status shows at once
- state stale: the item changed since it was read → a strip "Changed meanwhile · Refresh" (PAT-9)
- state read failed: a client command failed → a line naming the command with Retry and Show log (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Status | the item's derived status and overlays (ST-1, ST-2, ST-3) | read-only pills with text; never editable (UXR-GEN-004) |
| Trace | the items this one traces to and the items that trace to it, as chips grouped by layer | click opens the item; ⌘-click opens the trace (SCR-TRC-01); a criterion with no covering item shows a warning (UXR-GEN-015) |
| Decisions | every decision taken on the item: what was decided, by whom (alias), in which role, when; a reversal is a new row | read-only; a row opens the comment it carries |
| Evidence | the report, checks and diff the next decision rests on, with the base the diff is against | ⌘D opens the diff; the diff opens in an external tool on request (UXR-GEN-016) |
| Primary action | the one action this item offers the acting role: Decide…, or Open in <App> when another app owns the work | ⌘↩ for Decide…; hidden when the role has none (UXR-GEN-013) |

</div>

**Entry and exit.**

- entry: the inspector toggle (⌥⌘I) of the main window (SCR-SHELL-01); per-view memory: each view remembers whether it is open
- Decide… opens the gate sheet (DLG-GATE-01); Open in <App> follows UC-NAV-11
- Tab walks Status, Trace, Decisions, Evidence and the primary action

### SCR-SHELL-06 Inbox: awaiting my decision { #scr-shell-06 }

**Kind:** View · **Use cases:** [UC-NAV-02](navigation.md#uc-nav-02), [UC-NAV-06](navigation.md#uc-nav-06), [UC-NAV-08](navigation.md#uc-nav-08), [UC-NAV-10](navigation.md#uc-nav-10), [UC-NAV-11](navigation.md#uc-nav-11), [UC-SESS-03](sessions.md#uc-sess-03), [UC-DEF-04](define.md#uc-def-04), [UC-DEF-15](define.md#uc-def-15), [UC-SPEC-01](specify.md#uc-spec-01), [UC-VIBE-05](vibe.md#uc-vibe-05) · **Status:** draft

**Purpose.** The Inbox is the home view of every app. It is the answer to "what is waiting on me" across the whole workspace, and it is where a decision either happens or is handed to the app that owns it.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Inbox — SpecItOut", id: "SCR-SHELL-06", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Product Owner", selection: "Inbox", context: "CallSheet") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Waiting on you as Product Owner").font(.title2); Text("3 decisions").font(.callout).foregroundStyle(.secondary); Spacer(); Button("All my roles", systemImage: "chevron.up.down") }.id("E1").callout(1, alignment: .topTrailing)
    Text("Ran while you were away: 3 sessions, 11 checks passed, 2 decisions now wait").font(.caption).padding(6).border(.separator).cornerRadius(6).id("E4").callout(4, alignment: .topTrailing)
    List {
      Section("CallSheet definition") {
        Row("Approve · F-12 Call times per department", subtitle: "feature · waiting 2 days · chain of 2", detail: "SpecItOut").selected()
        Row("Approve · F-12.CR-1 Rounding rule", subtitle: "change request · waiting 5 h", detail: "SpecItOut")
      }
      Section("CallSheet-macOS") {
        Row("Answer · #57 Which time zone for call times?", subtitle: "needs-clarification · waiting 3 h", detail: "BuildItOut")
      }.id("E3").callout(3, alignment: .topTrailing)
    }
    .id("E2").callout(2, alignment: .topTrailing)
    .ref("F-NAV-1.AC1")
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 8) {
    Text("Evidence").font(.headline)
    HStack { IDChip(id: "F-12"); Pill(text: "ready", tint: "#f08c00") }
    Text("Definition review: 4 checks passed. Approving makes F-12 defined and raises 2 suspects on designs.").font(.caption)
    Button("Diff against 0.4.0  ⌘D")
    Button("Decide…  ⌘↩").buttonStyle(.borderedProminent).id("E6").callout(6, alignment: .top)
  }
  .padding(10).frame(width: 300).id("E5").callout(5, alignment: .topTrailing)
} terminal: {
  AgentDock(tabs: ["Definition-author · F-14", "Terminal"], lines: ["⏺ Reading feature F-14", "  ✓ 3 requirements drafted"])
}
```

**States.**

- state empty: nothing waits → "Nothing waits on you as Developer" with the agents now working and the next gates they will reach
- state stale: a project's list could not be read → that project's group shows a banner naming the failed command with Retry and Show log (PAT-5, DLG-CMN-04)
- state evidence missing: a gate has no evidence yet → the row is marked "Evidence missing"; Decide… is not offered and the inspector says what produces it
- state changed meanwhile: a listed item changed → the row is marked "Changed"; the sheet will ask for a fresh review (PAT-9)
- state agents: an agent waits on a person → the row shows the question's first line and the button Answer… (SCR-SESS-01)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Header | the acting role and the number of decisions waiting on it, with a control to list all my roles | text and a pop-up; changing the role is DLG-SHELL-02 |
| Decision list | every decision waiting on the acting role in every project: items at ready for the role's gate, questions at needs-clarification, agents waiting, failed runs, suspects on my items | grouped by project, oldest waiting first; a row shows kind, ID chip, title, age and owning app |
| Row owned elsewhere | a decision whose gate belongs to another app of the suite | the row shows the app's name and the button Open in <App>; selecting still shows the evidence (UC-NAV-11) |
| Digest | after an unattended run: what ran, which checks passed, what waits (V2) | a collapsible strip above the list; absent when nothing ran unattended |
| Evidence inspector | the selected row's item, its diff or report, checks and what deciding changes (SCR-SHELL-04) | read-only; the primary action is Decide… or Open in <App> |
| Primary action | Decide… for a decision this app owns | ⌘↩ opens the gate sheet (DLG-GATE-01); the row leaves the list when the decision is recorded |

</div>

**Entry and exit.**

- entry: Inbox in the sidebar (⇧⌘I); the home view of every app (APP-6); opening from a notification selects the row
- ↑ and ↓ move through rows; ⌘↩ decides; Return opens the item in its home view; ⌥Return opens it in a new window
- a chained gate (UC-NAV-08) opens the sheet at step 1 of the following steps; the list shows a "chain of 3" tag on the first row
- a row owned by another app opens there with Open in <App> (⌥⌘O); if that app is not installed the item opens read-only here (UC-NAV-11)

## UX requirements

### UXR-SHELL-001 Window sizes { #uxr-shell-001 }

Window sizes.

| | Statement |
|---|---|
| C1 | At 1280 points wide or more the window MUST show sidebar, content and inspector together; from 960 to 1279 the inspector MUST overlay the content; below 960 the sidebar MUST collapse; the minimum window size MUST be 800 by 560 points. |
| C2 | Hiding a part MUST NOT remove a function: every control of a hidden part is reachable from the toolbar or a menu. |
| V1 | Resize the window across each threshold and run the same decision at each width. |

### UXR-SHELL-002 Each window keeps its own context { #uxr-shell-002 }

Each window keeps its own context.

| | Statement |
|---|---|
| C1 | The project context, view, selection and acting role MUST be per window; the inbox and the agents MUST be per workspace. |
| C2 | A window MUST restore its own context at launch. |
| V1 | Open two windows in different roles; change one; the other is unchanged. Quit and relaunch; both return. |
