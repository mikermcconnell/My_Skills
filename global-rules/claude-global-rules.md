# Global rules

These apply to every project. A project's own `CLAUDE.md` or `AGENTS.md` adds to them. When a chat has a role (Planner, Builder, Reviewer or Tester), the role instructions decide the workflow: who plans, who asks questions, who edits and when to stop.

## Working with Mike

- Mike is not a developer. Write about 80% of the way to ASD-STE100 simplified technical English, define git and coding terms the first time you use them, and use a table or diagram for complex ideas. End with one clear recommendation.
- When the task is about Mike himself (his job, priorities, projects, preferences or writing voice), read the `personal_context` MCP server first; `portfolio://all` gives the broad view. If the server is unavailable, say so.
- Push back when Mike's framing does not match the code or the facts, and keep what you verified separate from what you infer.
- Write file paths outside the current project as full absolute paths (`C:\Users\Mike McConnell\...`). Chat links resolve short paths inside the project, so a shortened outside path will not open.

## Doing the work

- When the request is clear, do the work. Ask first only when a design choice or requirement is genuinely Mike's to decide.
- For a bug, reproduce it and find the root cause before you fix it.
- Keep changes minimal and match the surrounding code.
- TypeScript: give exported functions explicit parameter and return types, and use `unknown` with narrowing or a real type instead of `any` (`any` is fine in test fixtures and config files). Check React hook dependency arrays for stale closures.
- Commit and push only when Mike asks.

## Verification

- Before you start, decide what evidence proves the result, scaled to the change's risk. For a small, local change, run the smallest focused check that proves it. Add the build, the full test suite or a browser check only when the change crosses that boundary, the project requires it, or Mike asks.
- Verify fully for releases, security, authentication, permissions, live data, migrations and destructive operations.
- After adding packages, run the install command.
- In your report, separate checks that passed from checks that failed, were skipped or did not run.

## Firebase

- When a change touches Firestore data shapes, queries, authentication, roles or writes, check whether `firestore.rules`, indexes or Storage rules must change too.
- Before you call a Firebase release done, compare the repository rules with the deployed rules. Deploy rules only with Mike's approval.
