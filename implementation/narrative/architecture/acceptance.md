---
title: Tutorial steps as tests
---
# Tutorial steps as tests

The User Guide's tutorials are also the suite's acceptance tests. Each tutorial step becomes one test: it
drives the real app window through the actions the step lists, checks the visible result the step's
**What happens** line describes, and compares a picture of the window with an accepted picture from an
earlier build. This follows the HackCAD precedent.

## Keys

A step's key is `<tutorial>.<nn>`, for example `product-owner.04` for step 4 of the Product Owner
tutorial. Keys are stable. A tutorial that gains a step inserts it as `04a` and never renumbers, because
the keys name tests and accepted pictures.

## What a step test does

```mermaid
flowchart LR
  A[Restore the fixture workspace<br/>as the previous step left it] --> B[Drive the actions<br/>by element ID]
  B --> C[Read state through the clients<br/>labels, queue, documents]
  C --> D{Matches<br/>What happens?}
  D -- yes --> E[Compare the window picture<br/>with the accepted one]
  D -- no --> F[Fail: step, element, expected, actual]
```

- **Fixtures.** Each tutorial starts from a fixture workspace: local git repositories for CallSheet or
  ShotList-Prototype at a known state, with a stub forge. A step saves its workspace so the next step
  starts from it.
- **Driving.** Controls are found by the design's element IDs (`SCR-SHELL-06.E1`, `DLG-GATE-01.E4`),
  which the apps set as accessibility identifiers. The design's E clauses are therefore test hooks.
- **Agents.** Agent sessions in tests run a scripted stand-in for the agent CLI that replays recorded hook
  events and commands. No model is called, and the waiting-for-you, working and idle states are
  deterministic.
- **Checking.** State is read through the plugins' clients, never from the app's own memory, which follows
  from the thin-client rule (A-CORE-2). A failure names the step, the element, and the expected and actual
  values.
- **Pictures.** 1440×900, light appearance, one accepted baseline per platform. A difference beyond the
  threshold fails; a missing baseline passes as "not accepted".

## Steps that exist

None are scripted yet: the apps are not built. As each app is built, the first step of each of its
tutorials is scripted first, then the rest in order.
