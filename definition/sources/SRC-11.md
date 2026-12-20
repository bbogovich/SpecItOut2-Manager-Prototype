---
id: SRC-11
title: "The developer's note on splitting the app into a suite"
recorded: 2026-12-19
---

> Note that there may be good reason to not consolidate all into a single app and keep different functionalities separated so that the apps are focused and don't have bad UX.  So consider the split into SpecItOut for spec/definition management, MockItOut as designer-focused app, BuildItOut (new) as the development-focused for SIO, and VibeItOut as VIO variant and ArchItOut as we had already been investigating if this is a better option

Decision on 2026-12-19, asked and answered in the same session: the suite is adopted. This repository holds the suite design (the lifecycle split across the five apps, the shared core and UI kit, hand-offs and deep links, the Qt twin), details SpecItOut's own screens in full and outlines each sibling app; each sibling's full design goes in its own repository; the persona tutorials span the apps.
