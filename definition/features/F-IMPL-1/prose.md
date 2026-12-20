**Problem.** An implementation project holds many issues at different labels, and a developer has to read the issue list, the queue and the git history to learn what to do next. Agent sessions started by hand are often reused, so one issue's context leaks into the next.

**Change.** The developer sees issues grouped by work item in dependency order with the next action, accepts a batch once, and runs each issue in a session of its own. The app only reports and starts; the labels stay the agents' and the plugins'.
