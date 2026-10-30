# How servers are found

ShowStack does not ask you to register projects. It reads your project folders and works out which localhost servers
the code can start, on which port, and with which command. This runs every time ShowStack opens and every time you
click **CHECK STATUS** (usually a few seconds).

## 1. Which folders are searched

- Every folder in `projectRoots` (see [[Settings]]).
- Every folder Claude Code has opened, read from the project list in `%USERPROFILE%\.claude.json` (`~/.claude.json`
  on Linux; turn off with `"includeClaudeProjects": false`).

ShowStack never sweeps your whole profile, a drive root, or Windows system folders (`Windows`, `Program Files`,
`ProgramData`, `AppData`), even if one of them is listed. On Linux the same goes for your home folder, `/`, system
folders such as `/usr`, `/etc` and `/var`, and `~/.config`, `~/.local` and `~/.cache`.

Inside each folder it goes up to `scanDepth` levels deep (default 5), and stops at 20,000 folders. It skips:

- folders whose name starts with a dot (`.git`, `.venv`, `.next`...);
- `node_modules`, `venv`, `env`, `__pycache__`, `dist`, `build`, `bin`, `obj`, `target`, `out`, `coverage`,
  `site-packages`, `vendor`, `packages`, `tests`, `test`, `__tests__`, `logs`, `tmp`, `temp`;
- on Linux, `snap` and `lost+found` as well;
- names matching `excludeFolders` (default: `*backup*`, `*archive*`, `*.bak`, `old`, `TO BE DELETED`);
- junctions and symbolic links (no loops);
- OneDrive (and similar) folders that exist only in the cloud. Files are opened only when they are on disk, so
  scanning never triggers a download.

Each folder is listed once, and only a handful of small, specific files are ever opened (listed below, each under
256 KB).

## 2. How projects are grouped and named

Each server is shown under a **project**:

- a folder Claude Code has opened is a project, and everything inside it belongs to it;
- elsewhere under a `projectRoots` folder, the project is the first folder on the way down that looks like one: it
  has `.git`, `.claude`, `package.json`, `pyproject.toml`, `requirements.txt`, `CLAUDE.md`, `README.md`, a compose
  file, `go.mod` or `Cargo.toml`. If none does, the root's direct subfolder is used.

The project name is the folder name. A project three or more levels below a root shows its parent too
(`clients/acme`, not just `acme`). You can rename any project with `titles` in [[Settings]]. Inside a project, a server's name is its subfolder plus what it
is, for example `apps/web - Vite`.

## 3. What is detected

| Found in | Becomes | Start command | Port |
|---|---|---|---|
| `.claude\launch.json` | Each configuration Claude Code's preview uses | `runtimeExecutable` + `runtimeArgs`, as written | `port` |
| `package.json` scripts `dev`, `start`, `serve`, `develop`, `storybook` (first one that is a server) | Vite, Vite preview, Next.js, Nuxt, Astro, Create React App, Angular, webpack, Gatsby, Remix, Docusaurus, Storybook, Wrangler, Expo, Eleventy, Parcel, http-server, serve, or a Node server run with `node`/`tsx`/`ts-node`/`nodemon`/`bun <file>` | `npm`/`pnpm`/`yarn`/`bun run <script>` (from the lock file) | see below |
| `manage.py` | Django | `python manage.py runserver 127.0.0.1:8000` | 8000 |
| A `.py` file in the folder with an `if __name__ == "__main__":` block that runs `uvicorn.run`, Flask's `app.run`, aiohttp's `web.run_app`, or `serve_forever` / `HTTPServer` / `make_server` | uvicorn, Flask, aiohttp or Python HTTP | `python <file>` | see below |
| `compose.yaml`, `compose.yml`, `docker-compose.yml`, `docker-compose.yaml` | One row per service that publishes a port | `docker compose up -d <service>` | the published (host) port |
| `Properties\launchSettings.json` | ASP.NET, first profile with `commandName: Project` | `dotnet run --launch-profile <profile>` | from `applicationUrl` |

Python servers use the project's virtual environment (`.venv` or `venv`) when there is one, otherwise `python` from
`PATH`. Test files (`test_*.py`) are ignored. `package.json` scripts written for a Linux shell (`export X=...`,
`${VAR}`) are skipped, because Windows `npm` cannot run them.

On Linux, Python servers use `.venv/bin/python` or `venv/bin/python`, otherwise `python3`, and it is the scripts
written for the Windows shell (`set X=... &&`) that are skipped, because Linux `npm` cannot run them. A Python file
only counts as a Flask server when it also mentions Flask, so other programs that call `app.run()` are left alone.

## 4. How the port is worked out

In order, the first that applies:

1. `ports` in `showstack.json` for that server (you pinned it).
2. The start command: `--port 5180`, `-p 3100`, `PORT=4000`.
3. The code:
   - Vite: `server.port` in `vite.config.*`, or the default in `process.env.PORT ?? 5173`-style code;
   - Node servers: `const PORT = 3000`, `process.env.PORT || 3000`, `.listen(3000)` in the script's file;
   - Python: an `--port` argument default, `port=8000`, `PORT = 8000`, `os.environ.get("PORT", "8000")`.
4. The framework's default: Vite 5173 (preview 4173), Next.js/Nuxt/Remix/CRA/Docusaurus/serve 3000, Astro 4321,
   Angular 4200, webpack/http-server/Eleventy 8080, Gatsby 8000, Storybook 6006, Wrangler 8787, Expo 8081,
   Parcel 1234, uvicorn/Django/`http.server` 8000, Flask 5000, aiohttp 8080.
5. If the code only reads `PORT` from the environment and has no default, ShowStack gives the server a **fixed port of
   its own** between 5200 and 5899 (the same one every time, worked out from its folder and name), shows *(port picked
   by ShowStack)*, and sets `PORT` when it starts it.

**Duplicates.** A Claude Code `launch.json` entry is the authority for its port: code-based guesses on the same port in
the same project, or in the folder its script lives in, are dropped. Within one folder only one server per port is
kept.

## 5. Is it running?

ShowStack lists which programs are listening on which ports and which process started which. A server is **running**
when the program on its port is:

1. a process ShowStack started for it (or a child of one); or
2. a process whose command line contains the server's script (for example `dev_run.py`) or its folder path.

It is **probably running** when the program on its port is the right kind (Node for npm projects, Python for Python
servers, `dotnet` for .NET) and no other known server uses that port.

Otherwise the port is **in use by** another program: yellow, or red for a server Claude Code registered. Several
projects often share a default port such as 5173, and ShowStack tells them apart instead of guessing.

Compose services are running when Docker reports a container for that service started from that project's folder
(`com.docker.compose.project.working_dir` and `com.docker.compose.service` labels).

On Linux, the listening ports come from `/proc/net/tcp` and `/proc/net/tcp6` (sockets bound to localhost or to every
address), and the program behind each one from `/proc`. A port held by another user's process, whose `/proc` entries
ShowStack may not read, shows as *in use by another program (not yours)*.

## 6. Starting, restarting, installing

**Start** runs the server's command hidden, in its project folder, through `cmd.exe` (so `npm`/`pnpm` launchers work),
with output written to `%LOCALAPPDATA%\ShowStack\<project>-<server>.out.log` and `.err.log`. It sets `PORT` when the
port was picked by ShowStack. It then waits up to 60 seconds for the port to open. If the server exits or never opens
its port, the last lines of its log appear in red at the bottom of the window. On Linux the command runs directly, in
its own session, with the logs in `~/.local/state/showstack`.

**Restart** first stops the server: the process tree on its port (`taskkill /T /F`) and the process tree ShowStack
started last time. It waits for the port to free, then starts it again. ShowStack refuses to stop a program on the port
that it cannot tie to this server, and says so. On Linux it sends SIGTERM to the process group it started and to every
descendant of the process on the port, waits three seconds, and sends SIGKILL to anything still running.

**Compose services** start with `docker compose up -d <service>` and restart with `docker compose restart <service>`,
run in the project folder. Docker must be running. On Linux, **Start** on the Docker row runs
`systemctl --user start docker-desktop` (Docker Desktop for Linux), `systemctl --user start docker` (rootless Docker)
or `pkexec systemctl start docker` (the system service, which asks for your password), whichever is installed.

**Install** (shown when packages are missing) opens a console window in the folder with the lock file and runs that
project's install command (`npm install`, `pnpm install`, `yarn install` or `bun install`). ShowStack decides packages
are missing when the program the script runs (for example `vite`) has no Windows launcher (`node_modules\.bin\vite.cmd`)
in the project or its workspace. That also catches packages installed on Linux, WSL or in an online IDE. On Linux the
file checked is `node_modules/.bin/<program>`, and the install runs in your terminal.

ShowStack starts servers as separate processes, so they keep running when you close it.
