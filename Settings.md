# Settings

Settings live in **`showstack.json`**: in the ShowStack folder on Windows, and in `~/.config/showstack/` on Linux. It is
created with defaults the first time ShowStack runs, and it is not part of the repository, so updates never overwrite
it. Changes take effect the next time you click **CHECK STATUS** (servers) or **Rescan tools** (tools). `%VARIABLES%`
such as `%USERPROFILE%` are expanded; on Linux, `~` and `$HOME`-style variables are.

## Example

```json
{
  "requiredTools": ["Git", "Node.js", "npm", "pnpm", "Python", "GitHub CLI", "Claude Code"],
  "tools": [],
  "projectRoots": ["%USERPROFILE%\\source\\repos", "%USERPROFILE%\\dev"],
  "includeClaudeProjects": true,
  "scanDepth": 5,
  "excludeFolders": ["*backup*", "*archive*", "*.bak", "old", "TO BE DELETED"],
  "shellFolder": "%USERPROFILE%\\dev",
  "titles": { "%USERPROFILE%\\dev\\npo": "Non-profit site" },
  "ports": { "c:\\users\\you\\dev\\shop\\web|vite (npm run dev)": 5180 }
}
```

## Options

| Key | Default | Meaning |
|---|---|---|
| `requiredTools` | `["Git", "Node.js", "Python"]` | Catalog tool names that must be installed. A missing one shows a red box that can install it. See [[How Tools Are Found|How-Tools-Are-Found]] |
| `tools` | `[]` | Extra tools, in the same format as `tool-catalog.json` (`linux/tool-catalog.json` on Linux). An entry with a catalog tool's `name` replaces that entry |
| `projectRoots` | Windows: `%USERPROFILE%\source\repos`, `\repos`, `\dev`, `\.dev`, `\code`, `\projects`, `\Documents\GitHub`. Linux: `~/source/repos`, `~/repos`, `~/dev`, `~/.dev`, `~/code`, `~/projects`, `~/Projects`, `~/src`, `~/git`, `~/workspace`, `~/Documents/GitHub` | Folders that contain your projects. Missing folders are ignored |
| `includeClaudeProjects` | `true` | Also search every folder Claude Code has opened (from `%USERPROFILE%\.claude.json`, or `~/.claude.json` on Linux) |
| `scanDepth` | `5` | How many folder levels below each root to search |
| `excludeFolders` | `*backup*`, `*archive*`, `*.bak`, `old`, `TO BE DELETED` | Folder names or wildcards never searched |
| `shellFolder` | `%USERPROFILE%` (`~` on Linux) | Folder that the **Git Bash** box (Windows) or the **Terminal** box (Linux) opens in |
| `titles` | `{}` | Display names for projects: `{ "<project folder>": "Name" }` |
| `ports` | `{}` | Pin a server's port: `{ "<server key>": port }`. ShowStack then also sets `PORT` when starting it |

**Server keys** look like `c:\users\you\dev\shop\web|vite (npm run dev)`: the folder (lower case), a `|`, and the
server's detected name. On Linux they look like `/home/you/dev/shop/web|vite (pnpm run dev)`. The easiest way to find
one is in `inventory.json` (search for `"Key"`), in `%LOCALAPPDATA%\ShowStack` on Windows or `~/.local/state/showstack`
on Linux.

## Where ShowStack keeps its state

Everything ShowStack writes, apart from `showstack.json`, is in **`%LOCALAPPDATA%\ShowStack`** on Windows and in
**`~/.local/state/showstack`** on Linux:

| File | Contents |
|---|---|
| `inventory.json` | The last scan: tools found and servers detected |
| `started.json` | Which process ShowStack started for each server, so it can recognise and restart it |
| `hidden.json` | Servers you hid |
| `widget.json` | Window position, folded sections, and the All / Running choice |
| `widget.log` | Errors, if any |
| `<project>-<server>.out.log`, `.err.log` | Output of servers ShowStack started |

Deleting the folder resets ShowStack; it rebuilds everything on the next start.

## Checking from a console

`ShowStack-Report.ps1` runs a full scan and prints the same tools, services and servers as a table, which is handy
after changing settings:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ShowStack-Report.ps1
```

On Linux, `showstack-report.py` does the same:

```bash
python3 linux/showstack-report.py
```
