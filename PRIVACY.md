# Privacy policy

Last updated 2026-12-18.

delegate-skills is eight Markdown instruction files (skills) and one bash launcher that start another agent CLI (opencode, pi, mimo, hermes, kimi, codex or agy) as a background process in a git worktree. The project has no server, account, MCP server or hook, and its maintainer operates no service that receives your data.

## What the project collects

Nothing. The skills and the launcher do not collect, store, transmit or sell personal data, and they contain no analytics, telemetry or tracking. The launcher makes no network request of its own.

## Where your data goes

- **Your repository.** The launcher writes task state under `.delegate/` in your project: handoff documents, logs, PID and exit-code files, and git worktrees. It keeps `.delegate/` out of `git status` through the repository's `info/exclude`. Nothing there leaves your machine unless you send it.
- **The agent you delegate to.** This is the part that matters. The agent CLI the launcher starts reads the handoff document and the files in its worktree, and sends what it reads to its own model provider. It runs with your user's permissions, so it can also read other files and use the network. That processing is governed by the privacy policy and settings of that product and your account with it, not by this project. Check them before you delegate work on private code.
- **The agent that runs the skill.** The agent following a skill (Claude Code, Codex or another) likewise sends the text it reads to its own provider under that product's terms.
- **Support requests.** If you open an issue on the project's GitHub repository, GitHub stores it under GitHub's privacy statement and the maintainer reads it. Do not put secrets, credentials or personal data in an issue.

## Retention and your controls

The project keeps nothing of its own. To remove what the launcher wrote, delete `.delegate/` and the worktrees and branches it created (`delegate.sh cleanup` removes a merged task's worktree and branch). Logs under `.delegate/tasks/` can contain whatever the delegated agent printed, so treat them like your code.

See `SECURITY.md` for what a delegated agent can do on your machine.
