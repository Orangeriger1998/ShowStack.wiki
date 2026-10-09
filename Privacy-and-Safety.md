# Privacy and safety

ShowStack runs entirely on your computer, as you, with your normal permissions. This page lists everything it does
that touches your files, processes or the network.

## Network

- **No telemetry, no update checks, no accounts.** ShowStack itself makes no internet connections.
- The only internet traffic happens when **you** click to install something and confirm it: a winget install or a
  vendor's install script for a tool, or `npm`/`pnpm`/`yarn`/`bun install` for a project's packages. Those run in a
  visible console window.
- It talks to Docker only through the local `docker` command (`docker version`, `docker ps`, and `docker compose`
  when you start a service).
- It opens no ports and runs no local web server.

## What it reads

- **Folder and file names** inside the folders it searches (see [[How Servers Are Found|How-Servers-Are-Found]]).
- **The contents of a few small files** (under 256 KB, and only when they are actually on disk, never cloud-only
  OneDrive files): `package.json`, `vite.config.*`, the server file a `package.json` script runs, `.py` files at the
  top of a folder (up to 40 per folder), compose files, `Properties\launchSettings.json` and `.claude\launch.json`.
- **The project list in `%USERPROFILE%\.claude.json`** (folder paths only).
- **Which programs are installed**: the program names in your `PATH` folders, and the version each catalog tool prints.
- **Which programs are listening on ports**, and their command lines, to tell servers apart.

It does not read `.env` files, secrets, documents, browser data, Claude Code conversations, or model files, and it
never calls a local model's API.

## What it writes

- The clipboard, only when you click the copy icon. The report includes your computer name, folder paths and command
  lines; nothing is sent anywhere.
- `showstack.json` (created once, then only when you edit it).
- Its state folder, `%LOCALAPPDATA%\ShowStack` (saved scan, hidden list, window position, server logs).
- Desktop and Startup shortcuts, only when you run `Install.ps1`.

It never writes into your projects, except what you start: a server you start, or a package install you click, may
write to its own folder as it normally would.

## What it runs

- Each installed catalog tool once with its version argument (for example `git --version`), hidden, with no input,
  only during a tool scan. Desktop apps are never launched to read their version.
- `Get-NetTCPConnection` and the Windows process list, to see what is listening.
- When you click **Start**, **Restart** or **RESTART ALL**: the start command from your project's own files, or from
  Claude Code's `launch.json`, in that project's folder. This is the same as running `npm run dev` (or the project's
  equivalent) yourself, so only start projects you trust.
- When you click **Install**: the install command shown in the confirmation box, in a window you can watch.

## What it stops

ShowStack only stops a process when you click **Restart** or **RESTART ALL**, and only when the process on that
server's port is one it can tie to the server (one it started, or one whose command line contains the server's script
or folder, or the only plausible match). It then stops that process and its children. It **never** stops a program it
cannot tie to the server, and it has no "kill any port" button. Closing ShowStack does not stop servers it started.

## What it never does

- Delete or move files.
- Change system settings, the registry, firewall rules, services or scheduled tasks.
- Need or request administrator rights (a winget install you start may ask for them in its own window).
- Run anything in the background after you close it.
