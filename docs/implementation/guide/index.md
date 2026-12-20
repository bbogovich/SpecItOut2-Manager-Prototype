# User Guide

The SpecItOut suite carries a project from an idea to a release, or a prototype from a paragraph to a
graduated product, without juggling terminal windows and chat sessions. This guide teaches it through
**tutorials, one per persona**. Each tutorial walks one person through a real piece of work on an example
product, step by step, across whichever apps of the suite that work needs.

!!! info "Written during UX design"
    The apps do not exist yet. These tutorials were written from the design and describe the intended
    behaviour; they are also the design's review and, once the apps are built, their acceptance tests
    ([Tutorial steps as tests](../architecture/acceptance.md)).

## The apps

| App | You use it to |
|---|---|
| **SpecItOut** | set up workspaces and projects, define features, specify, accept and release, trace, read documentation, search the vault |
| **BuildItOut** | run the implementation queue, supervise agents, review code, verify, fix bugs |
| **VibeItOut** | prompt a prototype into existence, run its queue, graduate it |
| **MockItOut** | design screens and flows in mockitdown |
| **ArchItOut** | give verdicts, review features architecturally, make a specification ready |

Every app shows the same workspace, the same **Inbox** of decisions waiting on you, and the same **agent
dock**, so you can start in any of them.

## The example projects

- **CallSheet**, a macOS app for film crews' daily call sheets, developed with SpecItOut. It has a
  definition and a design (`CallSheet`), a specification (`CallSheet-Spec`) and an implementation
  (`CallSheet-macOS`).
- **ShotList-Prototype**, a VibeItOut prototype of a shot-list tool, started from one paragraph.

## Tutorials

| Persona | Tutorial | Apps |
|---|---|---|
| Workspace owner | [Set up a machine and start a product](tutorials/workspace-owner.md) | SpecItOut |
| Product Owner | [From a feature idea to an accepted release](tutorials/product-owner.md) | SpecItOut |
| UX designer | [Design a feature and get it approved](tutorials/ux-designer.md) | MockItOut, SpecItOut |
| Architect | [Verdict, architect review and spec-ready](tutorials/architect.md) | ArchItOut, SpecItOut |
| Spec Maintainer | [Turn pushed requirements into a released specification](tutorials/spec-maintainer.md) | SpecItOut |
| Developer | [Take a work item from batch to sign-off](tutorials/developer.md) | BuildItOut |
| QA tester | [Verify a work item and file a bug](tutorials/qa-tester.md) | BuildItOut |
| Solo developer | [One day in every role](tutorials/solo-developer.md) | SpecItOut, BuildItOut, VibeItOut |
| Prototyper | [From a paragraph to a graduated prototype](tutorials/prototyper.md) | SpecItOut, VibeItOut |
