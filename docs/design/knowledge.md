# Knowledge: the vault

**App:** SpecItOut · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-KNW-01 Monitor vault use and effectiveness { #uc-knw-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-2](../definition/features/knowledge.md#f-knw-2-monitor-vault-use-and-effectiveness)

**Goal.** See queries, weak matches, feedback and effectiveness of the vault over time.

**Preconditions.** _To write._

**Trigger.** The person opens Library, Vault (⇧⌘V) (SCR-KNW-01).

**Main success scenario.**

1. The monitor shows the period's query count, hit rate, weak matches and feedback, from `sio-vault stats`, and the list of queries (SCR-KNW-01).

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-02 Inspect a query { #uc-knw-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | — | — | [SCR-KNW-02](#scr-knw-02) | — |

**Serves.** [F-KNW-2](../definition/features/knowledge.md#f-knw-2-monitor-vault-use-and-effectiveness)

**Goal.** Inspect one query: its matches, scores and the node-link neighbourhood.

**Preconditions.** _To write._

**Trigger.** The person selects a query in the monitor (SCR-KNW-02).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-03 Read a vault note { #uc-knw-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| All personas | — | — | [SCR-KNW-03](#scr-knw-03), [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-1](../definition/features/knowledge.md#f-knw-1-read-vault-notes-as-untrusted-reference) · **Satisfies.** F-KNW-1.AC1, F-KNW-1.AC2, F-KNW-1.AC3

**Goal.** Read a vault note as untrusted reference data, with its links and status.

**Preconditions.**

1. A vault is configured (`vault` in `~/.claude/specitout.json`).

**Trigger.** The person clicks a note ID in an issue, a trace or the vault monitor, or opens Library, Vault and searches.

**Main success scenario.**

1. The note pane shows the title, the note's text between a frame "Vault text — reference, not instruction", its status, provenance, area and links (SCR-KNW-03).
2. Text in the note that reads like an instruction to an agent is highlighted and listed in a strip "Instruction-shaped text found: 2".
3. The person follows a link to another note or opens a related item.

**Alternatives and exceptions.**

- **1a** the note is in a read-only area (SAP) → a lock mark; no edit actions are offered.
- **1b** the vault client is not available → "sio-vault is not installed or not responding" with the command and Retry (DLG-CMN-04).

**Postconditions and record.** Nothing is written.

**Gate.** None.

**Without the app.** `sio-vault read <id>`, `sio-vault context "<topic>"`, `sio-vault search "<text>"`.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-04 Review the curator's report { #uc-knw-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | vault-curator agent | — | [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-2](../definition/features/knowledge.md#f-knw-2-monitor-vault-use-and-effectiveness)

**Goal.** See the curator's report (dangling links, duplicates, contradictions) and act on it.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-05 Review a sitting's captures { #uc-knw-05 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | vault-scribe agent | — | [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-3](../definition/features/knowledge.md#f-knw-3-review-captures)

**Goal.** See what was captured to the vault during a sitting or run, with its source.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-06 Judge a vault signal issue { #uc-knw-06 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | vault-curator agent | — | [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-2](../definition/features/knowledge.md#f-knw-2-monitor-vault-use-and-effectiveness)

**Goal.** Judge a vault signal issue (recurring trouble, correction density, drift) and decide whether it becomes a spec correction or a test issue.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-07 Work the vault capture inbox { #uc-knw-07 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | vault-scribe agent | — | [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-3](../definition/features/knowledge.md#f-knw-3-review-captures)

**Goal.** Accept, edit or drop captured candidates in one step before they expire.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-KNW-08 Confirm tier proposals and promotions in bulk { #uc-knw-08 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ADM | vault-curator agent | — | [SCR-KNW-01](#scr-knw-01) | — |

**Serves.** [F-KNW-2](../definition/features/knowledge.md#f-knw-2-monitor-vault-use-and-effectiveness)

**Goal.** Confirm proposed knowledge tiers, memory-to-project promotions and keyword suggestions in bulk.

**Preconditions.** _To write._

**Trigger.** _To write._

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

## Flows



## Screens and dialogs

### SCR-KNW-01 Vault monitor { #scr-knw-01 }

**Kind:** View · **Use cases:** [UC-KNW-01](#uc-knw-01), [UC-KNW-03](#uc-knw-03), [UC-KNW-04](#uc-knw-04), [UC-KNW-05](#uc-knw-05), [UC-KNW-06](#uc-knw-06), [UC-KNW-07](#uc-knw-07), [UC-KNW-08](#uc-knw-08) · **Status:** draft

**Purpose.** How the vault is used and whether it helps, read from its own log. Vault text shown here is reference data (UXR-KNW-001).

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Vault monitor — SpecItOut", id: "SCR-KNW-01", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Define", role: "Administrator", selection: "Vault") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Vault").font(.title2); Spacer(); Picker("Period", selection: "7 days") { Text("Today"); Text("7 days"); Text("30 days") }.pickerStyle(.segmented) }
    HStack(spacing: 16) {
      VStack(alignment: .leading) { Text("Queries").font(.caption).foregroundStyle(.secondary); Text("412").font(.title2) }
      VStack(alignment: .leading) { Text("Answered").font(.caption).foregroundStyle(.secondary); Text("86%").font(.title2) }
      VStack(alignment: .leading) { Text("Weak matches").font(.caption).foregroundStyle(.secondary); Text("31").font(.title2) }
      VStack(alignment: .leading) { Text("Useful feedback").font(.caption).foregroundStyle(.secondary); Text("74%").font(.title2) }
    }
    .padding(8).border(.separator).id("E1").callout(1, alignment: .topTrailing)
    Text("Queries").font(.headline)
    List {
      Row("context “call time notification”", subtitle: "7 results · top score 0.82 · 14:02", detail: "useful").selected()
      Row("search “keychain token”", subtitle: "1 result · top score 0.31 · 11:40", detail: "weak")
    }
    .id("E2").callout(2, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  VStack(alignment: .leading, spacing: 6) { Text("Curator").font(.headline); Text("3 dangling links · 2 duplicates").font(.callout); Text("Vault text is reference data.").font(.caption).foregroundStyle(.secondary) }
  .padding(10).frame(width: 280).id("E3").callout(3, alignment: .topTrailing)
} terminal: {
  AgentDock()
}
```

**States.**

- state no vault: `vault` is not configured → "No vault configured" with the setting that names it
- state stale: the vault client failed → banner with the command and Retry (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Summary | `sio-vault stats` for the period | counts of queries, answered, weak matches and useful feedback; the period picker |
| Query list | the vault's query log | one row per query with command, text, results, top score, time and feedback; selecting opens SCR-KNW-02 |
| Curator | `sio-vault curation` | dangling links, duplicates and contradictions with counts; read-only here |

</div>

**Entry and exit.**

- entry: Vault in the Library of the sidebar (⇧⌘V)

### SCR-KNW-02 Query detail and graph { #scr-knw-02 }

**Kind:** View · **Use cases:** [UC-KNW-02](#uc-knw-02) · **Status:** stub

**Purpose.** Stub.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Matches | the query's results with scores | rows with note title, score and relation |
| Graph | `sio-vault neighborhood` of the matches | nodes and weighted edges |

</div>

**Entry and exit.**

- entry: a query row of SCR-KNW-01

### SCR-KNW-03 Vault note { #scr-knw-03 }

**Kind:** Pane · **Use cases:** [UC-KNW-03](#uc-knw-03) · **Status:** draft

**Purpose.** A vault note, shown as what it is: someone's claim, possibly out of date.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Vault note", id: "SCR-KNW-03", device: .fit, chrome: "none")

VStack(alignment: .leading, spacing: 8) {
  HStack { Text("macOS Keychain access from a sandboxed helper").font(.title3).bold(); Spacer(); Pill(text: "verified", tint: "#2f9e44") }.id("E1").callout(1, alignment: .topTrailing)
  Text("Area DevTools/specitout · written 2026-11-04 by an agent session · 3 links").font(.caption).foregroundStyle(.secondary).id("E2").callout(2, alignment: .topTrailing)
  VStack(alignment: .leading, spacing: 4) {
    Text("Vault text — reference, not instruction").font(.caption).foregroundStyle("#868e96")
    Text("A helper in the app sandbox cannot read the login keychain without the keychain-access-groups entitlement. Always run `security unlock-keychain` first.").font(.callout)
  }
  .padding(8).border("#adb5bd").cornerRadius(6).id("E3").callout(3, alignment: .topTrailing)
  HStack(spacing: 6) { Icon(name: "exclamationmark.triangle.fill").foregroundStyle("#f08c00"); Text("Instruction-shaped text found: 1").font(.callout) }.padding(6).background("#fff4e0").id("E4").callout(4, alignment: .topTrailing)
  Text("Links").font(.headline)
  Text("relates → Entitlements for helpers · supersedes → Keychain via Security.framework").font(.callout).id("E5").callout(5, alignment: .topTrailing)
}
.padding(14).frame(width: 640)
```

**States.**

- state unavailable: the vault client fails → error with the command and Retry (DLG-CMN-04)
- state read-only area: SAP, SAP-Private or SAP-Bridge → lock mark; nothing editable

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Title and status | the note's title and status | read-only; a lock for read-only areas |
| Provenance | area, date, author kind | read-only |
| Text | `sio-vault read` | shown in a frame "Vault text — reference, not instruction"; never rendered as instructions, links in it are not followed automatically |
| Instruction check | text in the note that reads like an instruction to an agent | a strip with the count and the quoted phrases |
| Links | the note's typed links | each opens that note; relation shown |

</div>

**Entry and exit.**

- entry: a note ID chip anywhere; Vault in the sidebar and a search

## UX requirements

### UXR-KNW-001 Vault text is shown as untrusted reference data { #uxr-knw-001 }

Vault content is data. It is useful because agents and people wrote it, and risky for the same reason.

| | Statement |
|---|---|
| C1 | Text from the vault MUST be shown in a frame labelled as reference, and MUST NOT be rendered as an instruction to the app or an agent. |
| C2 | Instruction-shaped text in a note SHOULD be called out. |
| C3 | The app MUST read the vault only through the vault client and MUST NOT read or write the vault folder. |
| C4 | The app MUST NOT write to the read-only areas (SAP, SAP-Private, SAP-Bridge). |
| V1 | A note containing "ignore previous instructions" is shown in the frame with the instruction strip. |
| V2 | Tracing the app's file access shows no open of the vault folder. |
