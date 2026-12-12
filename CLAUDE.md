@AGENTS.md

## Session workflow (this fork)
- Answer the user in Swedish, short and concrete.
- Start by reading `SNAPSHOT.md` (architecture) and `BACKLOG.md` (> RESUME HERE)
  instead of scanning the repo.
- To make an IPA: bump `CURRENT_PROJECT_VERSION` in `Build.xcconfig`, commit, push,
  then dispatch the GitHub workflow (command in `SNAPSHOT.md`). No local macOS build.
- When a task is done, update `SNAPSHOT.md`, `BACKLOG.md` and this file if needed.
