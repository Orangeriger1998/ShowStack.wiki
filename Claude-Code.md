# Claude Code

ShowStack works without Claude Code, but it was built alongside it and understands two of its files.

## What ShowStack reads

| File | Used for |
|---|---|
| `%USERPROFILE%\.claude.json` (`~/.claude.json` on Linux) | Only the list of project folders Claude Code has opened, so those projects are searched even if they are outside `projectRoots`. Turn off with `"includeClaudeProjects": false` |
| `<project>\.claude\launch.json` | The servers Claude Code's preview starts (`preview_start`). Each configuration becomes a server row with exactly the command and port Claude uses. Works the same on Linux |

ShowStack does **not** read your conversations, transcripts, settings, memory, skills or credentials, and it never
writes anything into `.claude` folders.

## Claude-registered servers

Servers from `launch.json` are treated as the ones you actually use:

- their project group opens by default;
- **RESTART ALL** always starts or restarts them (other stopped servers are left alone);
- if another program holds their port, the row turns **red** rather than yellow;
- they win over ShowStack's own guesses on the same port, so you never see the same server twice.

Configurations whose command points into a Claude scratchpad or temporary folder (`AppData\Local\Temp`,
`AppData\Roaming\Claude\scratch-workspaces`; on Linux, `/tmp/claude/` or a `scratch-workspaces` folder) are ignored:
those are throwaway test copies, not your apps. If one is running, it appears under *Other local servers* as *Claude
test copy*.

## When Claude says "restart your server"

Open ShowStack, click **CHECK STATUS**, then **Restart** on that server, or **Start** if its light is yellow. Restarting
from ShowStack starts the new process in the project folder with the same command, so it picks up code changes.

## Tips for working with Claude Code

- When Claude creates a new dev server, ask it to give the server an explicit port (`--port 5180`, `server.port` in
  `vite.config`) or to add it to `.claude\launch.json`. Both make ShowStack detect it exactly.
- Ask Claude to avoid start scripts that use Linux shell syntax (`export X=...`), which Windows `npm` cannot run. On
  Linux the reverse applies: scripts written for the Windows shell (`set X=...`) are skipped.
- ShowStack's **Install** button replaces "run `npm install` first" instructions.

### Optional: teach Claude about ShowStack

You can add a Claude Code skill that tells Claude to keep
ShowStack in mind, for example to register new servers in `launch.json` and to tell you which ShowStack button to press
instead of giving terminal commands. A minimal `~/.claude/skills/showstack/SKILL.md`:

```markdown
---
name: showstack
description: Use when you start or add a localhost dev server, install a dev tool, or tell the user to start or restart a server. The user runs servers from the ShowStack widget.
---
The user manages local servers with ShowStack (a desktop widget that finds servers in project code).
- Give every new dev server an explicit, unique port, or add it to the project's .claude/launch.json.
- Avoid package.json scripts that only work in one shell (Linux `export X=...` on Windows, Windows `set X=...` on Linux).
- To have the user start or restart a server, name the ShowStack project and server and the button:
  "In ShowStack, click CHECK STATUS, then Restart on <project>: <server>."
```
