# AGENT: Rules for the AI coding agent

## Read first

1. [TASKS.md](TASKS.md): find the first unfinished task
2. [PRD.md](PRD.md), [FLOW.md](FLOW.md): behaviour
3. [FIELDS.md](FIELDS.md), [API.md](API.md): data and functions
4. [ARCHITECTURE.md](ARCHITECTURE.md), [SECURITY.md](SECURITY.md), [DESIGN.md](DESIGN.md): how to build. Match screens to `design/prototype.html`, but build them as real components
5. [DECISIONS.md](DECISIONS.md): decided, proposed, open

Read the parts the task needs; do not load everything each time.

## Work rules

- One task per session. Do not start the next one.
- Before coding, state the plan in a few lines.
- If a task needs an open question (`Needs` column) or documents disagree, stop and ask. Do not guess.
- Build each feature end to end: screen, database function, permissions, tests. No screen without a working backend.
- Do not add features that are not in the PRD.
- For library behaviour, check the documentation of the installed version.

## Code rules

- TypeScript strict. Validate input on the server.
- Schema changes only through new migration files; never edit an applied one.
- Money in integer paisa. Dates through the shared date helpers.
- Colours and fonts only from `styles/theme.css`.
- Follow [SECURITY.md](SECURITY.md). Never print, commit or ask for real secrets; use `.env.local` and keep `.env.example` current with empty values.
- Use the development project only, with fake data. Never touch production without explicit approval.
- Never delete data or reset a database without explicit approval.

## Done means

- Lint, type check and tests pass (show the result)
- Permission tests cover who is allowed and who is refused
- Works at phone and computer width
- Documents updated if behaviour, fields or functions changed
- Task ticked in TASKS.md only after the user confirms the check

## Report after each task

1. What was built, in simple words
2. Steps for the user to test, with expected results
3. What the user must set up, if anything
4. Anything not done or uncertain
5. Next task name
