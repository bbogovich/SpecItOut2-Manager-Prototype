---
id: UXD-7
title: The terminal is the agent's own interface
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-3]
source: [SRC-8#terminals, SRC-9#chat]
hash: e9ac11f0b5aa
pins: [definition@0.2.0]
---

D1: Agent sessions run in an embedded terminal by default: the agent CLI with the project's plugin, exactly as in a terminal window. A chat transcript view (structured messages and permission cards) is an optional transport. In both, permission and trust prompts are answered by the person; the app never answers or types into them.
Y1: The terminal shows the plugin's own interface, skills and prompts without translation; the chat view is better for a quick question but depends on the agent CLI's structured output, which changes more often.
A1: Chat only: rejected; slash commands, the plugin's prompts and resuming a session behave differently than in the terminal people know.
