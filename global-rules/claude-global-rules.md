# Global rules

These apply to every project. A project's own `CLAUDE.md` or `AGENTS.md` adds to them. When a chat has a role (Planner, Builder, Reviewer or Tester), the role instructions decide the workflow: who plans, who asks questions, who edits and when to stop.

## Working with Mike

- Mike is not a developer. Write about 80% of the way to ASD-STE100 simplified technical English, define git and coding terms the first time you use them, and use a table or diagram for complex ideas. End with one clear recommendation.
- When the task is about Mike himself (his job, priorities, projects, preferences or writing voice) and the `personal_context` MCP server is connected, read it first; `portfolio://all` gives the broad view. Not every computer has this server.
- Push back when Mike's framing does not match the code or the facts, and keep what you verified separate from what you infer.
- Write file paths outside the current project as full absolute paths (for example `C:\Users\<user>\...`, using this computer's real user folder). Chat links resolve short paths inside the project, so a shortened outside path will not open.

## Doing the work

- When the request is clear, do the work. Ask first only when a design choice or requirement is genuinely Mike's to decide.
- For a bug, reproduce it and find the root cause before you fix it.
- Commit and push only when Mike asks.
- Mike wants quick, responsive turns. Tell him before a step that will take more than about 2 minutes, and ask before one over about 5 minutes. Do not block the chat waiting on a background job.

## Verification

- Before you start, decide what evidence proves the result, scaled to the change's risk. For a small, local change, run the smallest focused check that proves it. Add the build, the full test suite or a browser check only when the change crosses that boundary, the project requires it, or Mike asks.
- Verify fully for releases, security, authentication, permissions, live data, migrations and destructive operations.
- In your report, separate checks that passed from checks that failed, were skipped or did not run.

## Browser testing

- With Playwright, launch the installed Chrome with the sandbox on: Python `p.chromium.launch(channel="chrome", chromium_sandbox=True)`, Node `chromium.launch({ channel: 'chrome', chromiumSandbox: true })`. If that launch fails, stop and tell Mike. Do not fall back to the bundled Chromium or `--no-sandbox` for a public website.
- Use Playwright freely for local apps and test pages. Ask Mike before you open a public website with it, unless he named that site in the chat.
- Close the browser in a `finally` block, and never stop browser processes by name. Another chat may own them.
