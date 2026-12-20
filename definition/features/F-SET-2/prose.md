**Problem.** A person works on several projects at once, some SpecItOut projects and some prototypes, in different folders. Without a shared list, each tool has to be pointed at each project again, and a project with the wrong plugin enabled fails in confusing ways.

**Change.** The suite keeps one list of workspaces per person. It finds projects by their manifest, tells the two kinds apart, flags a wrong plugin setup and fixes it with the person's consent.
