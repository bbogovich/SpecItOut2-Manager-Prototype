# Cost and process reports

**App:** SpecItOut · **Stage:** Throughout · **Personas:** 

## Use cases

### UC-CST-01 See an issue's cost { #uc-cst-01 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-DEV | — | — | [SCR-IMPL-02](implement.md#scr-impl-02), [SCR-CST-01](#scr-cst-01) | — |

**Serves.** [F-CST-1](../definition/features/reports.md#f-cst-1-cost-per-issue-requirement-and-model)

**Goal.** See an issue's cost: tokens by task and model, with the price when pricing is set.

**Preconditions.** _To write._

**Trigger.** The person opens an issue's detail (SCR-IMPL-02), which shows its cost from `sio-cost report --by task`.

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-CST-02 See cost per requirement { #uc-cst-02 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-ARC | — | — | [SCR-TRC-01](trace.md#scr-trc-01) | — |

**Serves.** [F-CST-1](../definition/features/reports.md#f-cst-1-cost-per-issue-requirement-and-model)

**Goal.** See implementation cost per requirement and per version in the trace.

**Preconditions.** _To write._

**Trigger.** The person turns on Cost in the trace (UC-TRC-01 S5).

**Main success scenario.**

1. _To write._

**Alternatives and exceptions.** _To write._

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** _The equivalent `sio` command, skill or agent._

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-CST-03 Produce a cost report { #uc-cst-03 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | — | — | [SCR-CST-01](#scr-cst-01) | — |

**Serves.** [F-CST-1](../definition/features/reports.md#f-cst-1-cost-per-issue-requirement-and-model) · **Satisfies.** F-CST-1.AC1, F-CST-1.AC2, F-CST-1.AC3, F-CST-1.AC4

**Goal.** Produce a cost report by requirement, area, model or month, and export it as CSV.

**Preconditions.** _To write._

**Trigger.** The person opens Library, Reports, Cost (SCR-CST-01).

**Main success scenario.**

1. The report shows a table for the chosen grouping with tokens, requests and, when pricing is set, price (SCR-CST-01).
2. The person changes the grouping (requirement, issue, task, model, agent) or the period, and clicks Export CSV.

**Alternatives and exceptions.**

- **1a** no pricing configured → the price column is absent and a note says how to set it.

**Postconditions and record.** _To write._

**Gate.** _None, or: who decides, the evidence required first, what is recorded._

**Without the app.** `sio-cost report --by requirement`, `sio-cost report --by model`; `vio-cost report --by issue` for a prototype.

**UX requirements.** _To link._ · **Sources.** _To cite._

### UC-CST-04 Review process health { #uc-cst-04 }

| Primary persona | Other actors | Release | Screens | Flow |
|---|---|---|---|---|
| PER-SOLO | — | — | [SCR-CST-02](#scr-cst-02) | — |

**Serves.** [F-CST-2](../definition/features/reports.md#f-cst-2-process-health)

**Goal.** See touchpoints per work item against the budget, cycle times, and where work waits.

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

### SCR-CST-01 Cost report { #scr-cst-01 }

**Kind:** View · **Use cases:** [UC-SESS-06](sessions.md#uc-sess-06), [UC-CST-01](#uc-cst-01), [UC-CST-03](#uc-cst-03) · **Status:** draft

**Purpose.** Cost by the dimensions the cost client records. It replaces the report page of the first design.

**Mockup.**

```mockitdown
import SwiftUI
import "sio/shell"
@Screen(title: "Cost report — SpecItOut", id: "SCR-CST-01", device: .desktop, chrome: "macos")

SIOWindow(app: "SpecItOut", views: ["Define", "Specify", "Release", "Trace"], view: "Release", role: "Solo", selection: "Reports") content: {
  VStack(alignment: .leading, spacing: 8) {
    HStack { Text("Cost").font(.title2); Spacer(); Picker("By", selection: "requirement") { Text("requirement"); Text("issue"); Text("task"); Text("model"); Text("agent") }.pickerStyle(.segmented); Picker("Period", selection: "November") { Text("November"); Text("October") }; Button("Export CSV", systemImage: "square.and.arrow.up") }.id("E1").callout(1, alignment: .topTrailing)
    Table {
      TableRow { Text("Requirement").bold(); Text("Issues").bold(); Text("Tokens").bold(); Text("Price").bold() }
      TableRow { IDChip(id: "R-CAL-004"); Text("3"); Text("1.2M"); Text("$14.80") }
      TableRow { IDChip(id: "R-CAL-009"); Text("1"); Text("310k"); Text("$3.10") }
      TableRow { Text("no requirement").foregroundStyle(.secondary); Text("2"); Text("96k"); Text("$0.90") }
    }
    .id("E2").callout(2, alignment: .topTrailing)
    Text("Total 1.6M tokens · $18.80 · priced from ~/.claude/specitout.json").font(.caption).foregroundStyle(.secondary).id("E3").callout(3, alignment: .topTrailing)
  }
  .padding(12)
} inspector: {
  EmptyView()
} terminal: {
  AgentDock()
}
```

**States.**

- state no data: nothing recorded → "No cost recorded yet" with the plugin command that records it
- state no pricing: no `pricing` in the settings → no price column; a note says how to set it
- state stale: the client failed → banner with the command and Retry (DLG-CMN-04)

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Controls | the cost client's dimensions | By requirement, issue, task, model or agent; period; Export CSV |
| Table | `sio-cost report --by <dimension>` | rows with tokens, requests and the price when pricing is configured; a row opens the issue or requirement |
| Total | the sum of the table | tokens and price; names where pricing comes from |

</div>

**Entry and exit.**

- entry: Reports in the sidebar; Open cost report from a session (UC-SESS-06)

### SCR-CST-02 Process health { #scr-cst-02 }

**Kind:** View · **Use cases:** [UC-CST-04](#uc-cst-04) · **Status:** stub

**Purpose.** Stub. From SRC-2#SCR-RPT-02.

**Mockup.** _To draw._

**States.** _Empty · loading · populated · error · read-only._

**Elements.** The numbers are the markers in the mockup.

<div class="sio-elements" markdown>

| Element | Content source | Behaviour |
|---|---|---|
| Process health | touchpoints, cycle times and waiting | per work item against the budget |

</div>

**Entry and exit.**

- entry: Reports, Process health

## UX requirements


