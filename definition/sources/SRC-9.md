---
id: SRC-9
title: "BusySpec Monitor (BusyWork Desktop)"
recorded: 2026-12-19
---

> Recorded by reference: DevTools/external/BusySpec-Monitor, an Electron (and experimental .NET Positron) monitor for Claude Code workspaces. Ideas carried over: activity from per-session Claude hooks written to a state file (idle, working, awaiting) with output scraping only as a fallback; a chat transport over claude -p stream-json with permission requests shown as Allow and Deny cards; a sessions list with coloured dots and a flashing row for a session awaiting the person; a Needs Attention board grouped by project; a per-project job queue run one at a time with a completion sentinel and a stall warning; the spec editor: an annotated overlay build, block picking, a request file, an agent draft, a diff and an Accept gate. Not carried: output scraping as the primary signal, editing ~/.claude.json to pre-trust folders, one session per repository, poll-only refresh. Cite as SRC-9#activity.
