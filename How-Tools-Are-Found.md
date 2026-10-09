# How tools are found

ShowStack ships with `tool-catalog.json`, a list of 99 developer tools and where each one usually lives. It shows a
box for every catalog tool that is installed, plus a red box for every *required* tool that is missing.

## When it runs

On the first start, and when you click **Rescan tools** (also after an install from a red box). The result is saved,
so normal starts show the saved list instantly.

## Step by step

1. **Refresh PATH.** ShowStack re-reads the machine and user `PATH` from the registry, so tools installed after it
   opened are seen without restarting it.
2. **Index PATH.** It lists every `.exe`, `.cmd`, `.bat` and `.com` in the `PATH` folders. When two folders have the
   same program, the first wins, as it does for Windows itself. The Microsoft Store's `python.exe` placeholders are
   ignored, because they open the Store instead of running Python.
3. **Locate each tool.** A tool is found if any of its `commands` is on `PATH`, otherwise if any of its `paths`
   exists. Paths may use `%VARIABLES%` and `*` wildcards (the highest-sorting match wins, which usually means the
   newest version).
4. **Read versions, in parallel.** Each found command-line tool is run once with its `versionArgs` (for example
   `--version`) in a hidden window with no input. All of them together get 15 seconds. The first line of output is
   the detail; a number like `1.2.3` in it is the version.
   - Green: it exited normally with output, or its output contains a version number.
   - Yellow: it was found but printed no version, errored, or ran out of time. Example: `dotnet` present but no
     .NET SDK installed.
5. **Desktop apps are never launched.** Tools without `versionArgs` (VS Code, Visual Studio, Cursor, Postman...)
   take their version from the program file's version information.

## Categories in the catalog

| Category | Examples |
|---|---|
| Languages | Node.js, Python, py launcher, Deno, Bun, .NET, Java, Go, Rust, Ruby, PHP, Perl, R, Julia, Dart, Flutter, Kotlin, Lua, Zig, Elixir, GCC, Clang |
| Package managers | npm, pnpm, Yarn, pip, uv, pipx, Poetry, Conda, Cargo, Composer, Maven, Gradle, NuGet, nvm, Volta, winget, Chocolatey, Scoop |
| Source control | Git, Git Bash, GitHub CLI, Git LFS, GitHub Desktop |
| Containers & cloud | Docker, Podman, WSL, kubectl, Helm, Minikube, Terraform, Azure CLI, AWS CLI, Google Cloud, Fly.io, Vercel, Netlify, Firebase, Supabase, Wrangler, Heroku, ngrok, cloudflared |
| Databases | PostgreSQL, MySQL, SQLite, MongoDB Shell, Redis CLI, SQL Server LocalDB, sqlcmd |
| Editors & AI | Claude Code, Codex CLI, Gemini CLI, Copilot CLI, Aider, Ollama, LM Studio, llama.cpp, VS Code, Cursor, Windsurf, Zed, Visual Studio, Android Studio, IntelliJ IDEA, PyCharm, Neovim, Sublime Text, Notepad++, Postman |
| Typesetting | Typst, Tectonic |
| Build tools | Android SDK (adb), CMake, Make, Ninja, FFmpeg, Playwright |

## Required tools and installing

List the tools you cannot work without in `requiredTools` in `showstack.json`, using catalog names:

```json
"requiredTools": ["Git", "Node.js", "npm", "pnpm", "Python", "GitHub CLI", "Claude Code"]
```

A missing required tool gets a red box. Clicking it shows the exact install command and asks for confirmation. If you
agree, a console window opens and runs it, so you can watch progress and answer any prompt yourself (winget license
agreements, Windows admin prompts). When you close that window ShowStack rescans.

Install commands come from the catalog:

- `winget`: a winget package id, run as `winget install --id <id> --exact --source winget`. ShowStack calls winget by
  its full path, because it is often not on `PATH`.
- `install`: a PowerShell command, used for tools distributed through npm or an official install script, for example
  `npm install -g pnpm` or `irm https://bun.sh/install.ps1 | iex`.

Optional tools that are missing are simply not shown.

## Adding a tool

Add an entry to `tools` in `showstack.json` (just for you), or to `tool-catalog.json` (for everyone; pull requests
welcome). An entry in `tools` with the same `name` as a catalog entry replaces it.

```json
{
  "name": "uv",
  "category": "Package managers",
  "commands": ["uv"],
  "paths": ["%USERPROFILE%\\.local\\bin\\uv.exe"],
  "versionArgs": ["--version"],
  "install": "irm https://astral.sh/uv/install.ps1 | iex"
}
```

| Field | Meaning |
|---|---|
| `name` | Label on the box; also the name used in `requiredTools` |
| `category` | Shown in the tooltip |
| `commands` | Program names to look for on `PATH` |
| `paths` | Install locations to check when it is not on `PATH` (`%VAR%` and `*` allowed) |
| `versionArgs` | Arguments that print the version and exit. Omit for desktop apps |
| `open` | `"app"` makes the box open the program when clicked; `"shell"` opens it in `shellFolder` (Git Bash) |
| `winget` / `install` | How to install it when it is required and missing (`install` wins if both are given) |
