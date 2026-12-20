---
title: "Features: Knowledge: the vault"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.KNW
---

# Features: Knowledge: the vault

**App:** SpecItOut. **Stage:** Throughout.

### F-KNW-1 — Read vault notes as untrusted reference

**Problem.** A note that says do this can steer an agent or a reader that trusts it.

**Change.** Vault text is shown as reference data, with provenance, and nothing is read around the vault client.

**F-KNW-1.UC-1 — Read a vault note**

**Actor:** All personas

**Precondition:** A vault is configured.

**Goal:** Read a note and judge its trust.

**Outcome:** I read the note and its links knowing it is reference.

### F-KNW-2 — Monitor vault use and effectiveness

**Requires:** F-KNW-1

**Problem.** Whether the vault helps is a feeling unless queries and their outcomes are counted.

**Change.** One view of vault use, per query and over time.

**F-KNW-2.UC-1 — Monitor vault use and effectiveness**

**Actor:** PER-ADM

**Precondition:** A vault with a query log.

**Goal:** See how the vault is used.

**Outcome:** I knew where the vault helps and where it misses.

### F-KNW-3 — Review captures

**Requires:** F-KNW-1

**Problem.** Agents write to the vault on their own; unreviewed notes slowly lower its value.

**Change.** Captures are reviewed in one place.

**F-KNW-3.UC-1 — Review captures**

**Actor:** PER-SOLO, PER-ADM

**Precondition:** A sitting or run with captures.

**Goal:** Keep what is true and drop the rest.

**Outcome:** The captures were judged.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
