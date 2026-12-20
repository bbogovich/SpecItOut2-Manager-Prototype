---
id: UXR-GEN-018
title: Accessibility baseline
status: active
version: 0.1.0
rev: 0
maturity: draft
area: GEN
serves: [F-GEN-2]
source: [SRC-2#accessibility]
hash: 1d7c58dfaf50
pins: [definition@0.2.0]
---

C1: Every chip, pill and state dot MUST have a VoiceOver label with its kind, value and state (for example "Approve, feature F-12, waiting two days").
C2: Every gate MUST be decidable from the keyboard alone.
C3: Colour MUST NOT be the only signal of any state; each state MUST also differ by text or shape.
C4: Text and controls MUST meet WCAG 2.2 AA contrast (4.5:1 text, 3:1 large text and controls) in light and dark appearance, MUST scale with system text size, and MUST honour Reduce Motion.
C5: A terminal or transcript tab MUST be readable by VoiceOver line by line.
V1: Walk each screen with VoiceOver; every chip reads in full.
V2: Decide a gate with the keyboard only.
V3: Run the contrast check on each mockup in both appearances.
V4: Switch to the largest text size; nothing is cut off.
