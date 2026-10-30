# ShowStack on Linux

ShowStack runs on Linux Mint, and on any Linux desktop with Python 3 and GTK 3, from the `linux` folder of the same
download. The window, the lights, the buttons and the settings are the ones described on the other pages of this wiki;
this page covers how to install it on Linux and what is different underneath.

## Requirements

- Linux Mint 20 or later (Cinnamon, MATE and Xfce editions alike), or any distribution with Python 3.8 or later and
  GTK 3.
- Python's GTK 3 bindings: the `python3-gi` and `gir1.2-gtk-3.0` packages. Mint ships them. `install.sh` installs them
  if they are missing (the only step that asks for your password).
- No root rights for ShowStack itself.

Optional, only for the features that use them: Docker (the Docker row and compose servers), Flatpak (to detect apps
installed as Flatpaks), and Node.js / Python for the projects you want to run. Rounded corners need a compositing window
manager (Cinnamon's, MATE's and Xfce's compositors are on by default); without one the window is square. Remembering
the window position needs X11, which Mint uses.

## Install

1. Get the files: **Code > Download ZIP** on the repository page and extract it to a permanent folder (for example
   `~/Tools/ShowStack`), or:
   ```bash
   git clone https://github.com/Orangeriger1998/ShowStack.git
   ```
2. In that folder, run:
   ```bash
   bash linux/install.sh
   ```
   To also open ShowStack every time you sign in:
   ```bash
   bash linux/install.sh --startup
   ```
3. Open **ShowStack** from the menu, or double-click it on the desktop. Mint may ask once whether to allow launching
   it; choose *Allow Launching* or *Trust and Launch*.

`install.sh` does four things and nothing else:

- checks for the GTK bindings and, only if they are missing, installs `python3-gi` and `gir1.2-gtk-3.0` with apt;
- makes `linux/showstack.py` and `linux/showstack-report.py` executable;
- writes a menu entry, `~/.local/share/applications/showstack.desktop`, that runs `python3 <folder>/linux/showstack.py`
  with the ShowStack icon, and copies it to your desktop, marked as trusted (Nemo and Nautilus only run desktop files
  they trust);
- with `--startup`, copies the same entry to `~/.config/autostart`.

The menu entry points at the folder you extracted; nothing is copied anywhere else. Keep the folder where it is. If
you move it, run `bash linux/install.sh` again.

To run ShowStack without installing anything:

```bash
python3 linux/showstack.py
```

Only one copy runs at a time. A second launch brings the open widget to the front (on Windows, a second launch is
ignored).

## First run

The first time ShowStack opens it:

1. creates `~/.config/showstack/showstack.json` with default settings (see [[Settings]]);
2. shows the splash screen while it looks for installed tools and for servers in your project folders (about 10
   seconds);
3. saves what it found in `~/.local/state/showstack/inventory.json`, so later starts open straight onto the saved tool
   list and only re-check servers.

If it finds no servers, point it at your code: edit `projectRoots` in `showstack.json` and click **CHECK STATUS**. The
Linux defaults are `~/source/repos`, `~/repos`, `~/dev`, `~/.dev`, `~/code`, `~/projects`, `~/Projects`, `~/src`,
`~/git`, `~/workspace` and `~/Documents/GitHub`.

## What is different from Windows

Everything you see works the same: the tool boxes, Docker, the servers found in your project code with their green,
yellow and red lights, Start / Restart / Install, folding sections, the All | Running switch, the copy icon that puts
the whole stack on the clipboard as Markdown, hiding servers, and opening folders. Under the hood:

| | Windows | Linux |
|---|---|---|
| Runs on | Windows PowerShell 5.1 + WPF | Python 3 + GTK 3 (PyGObject) |
| Tool catalog | `tool-catalog.json` (99 tools; winget, `%ProgramFiles%` paths) | `linux/tool-catalog.json` (105 tools; apt, Flatpak, `~/.local/bin`, `~/.cargo/bin`...) |
| Installing a tool | winget or the vendor installer, in a PowerShell window | `sudo apt install`, Flatpak or the vendor installer, in your terminal |
| Settings | `showstack.json` next to the app | `~/.config/showstack/showstack.json` |
| Saved state and logs | `%LOCALAPPDATA%\ShowStack` | `~/.local/state/showstack` |
| Docker | Starts Docker Desktop | Starts the Docker service (asks for your password), rootless Docker or Docker Desktop for Linux, whichever you have; tells you when your user is not in the `docker` group |
| Folder icon | File Explorer | Your file manager (Nemo, Caja, Thunar...) |
| Second launch | Ignored | Brings the open widget to the front |

## How tools are found on Linux

A menu launcher does not run your `.bashrc` or `.profile`, so the `PATH` it starts with often lacks Node from nvm,
Rust from rustup, or anything else your shell adds. ShowStack therefore starts your login shell once per scan
(`$SHELL -lic`, with an 8 second limit), reads the `PATH` it ends up with, and merges it with its own `PATH` and the
usual places tools install themselves: `~/.local/bin`, `~/.cargo/bin`, `~/.bun/bin`, `~/.deno/bin`, `~/go/bin`,
`~/.fly/bin`, `~/.volta/bin`, `~/.dotnet` and `~/.dotnet/tools`, `~/.local/share/pnpm`, `~/.yarn/bin`,
`~/.npm-global/bin`, `/usr/local/bin`, `/usr/local/go/bin`, `/snap/bin`, the Flatpak export folders, and Homebrew
(`/home/linuxbrew/.linuxbrew/bin`). When the shell did not pick a Node version, the newest one under `~/.nvm` is used.
Servers that ShowStack starts inherit this merged `PATH`, so they find the same tools.

A tool is found when one of its `commands` is on that `PATH`, otherwise when one of its `paths` exists, otherwise
when its `flatpak` id appears in `flatpak list`. See [[How Tools Are Found|How-Tools-Are-Found]].

## Servers on Linux

Ports and processes are read from `/proc`. A server ShowStack starts runs in its own session (process group), in its
project folder, with its output in `~/.local/state/showstack/<project>-<server>.out.log` and `.err.log`. Closing the
widget does not stop it, and **Restart** ends the whole process tree it started. Python servers use the project's
`.venv/bin/python` or `venv/bin/python` when there is one, otherwise `python3`. See
[[How Servers Are Found|How-Servers-Are-Found]].

## Docker on Linux

The Docker row is green when `docker version` reaches the engine. When Docker is stopped, **Start** runs whichever of
these the machine has: `systemctl --user start docker-desktop` for Docker Desktop for Linux, `systemctl --user start
docker` for rootless Docker, or `pkexec systemctl start docker` for the system service, which asks for your password
in a dialog (without pkexec, `sudo systemctl start docker` runs in a terminal window instead). If the engine is running
but the `docker` command answers *permission denied*, the row turns red and tells you what to do: run
`sudo usermod -aG docker $USER`, then sign out and in.

## Installing tools and packages

A red tool box, or a yellow **Install** button on a server, shows the exact command and asks for confirmation. If you
agree, ShowStack opens your terminal (x-terminal-emulator, gnome-terminal, xfce4-terminal, mate-terminal, konsole,
tilix, alacritty, kitty or xterm, whichever is found first) and runs the command there in an interactive login shell,
so you can watch progress and answer prompts yourself, including the password `sudo` asks for. When the command ends,
the window says *Finished. Press Enter to close this window*; when you close it, ShowStack checks again.

Tool commands come from `linux/tool-catalog.json`: `apt` package names, run as `sudo apt install -y <packages>`, or an
`install` command such as `curl -LsSf https://astral.sh/uv/install.sh | sh`. Project packages install with
`npm install`, `pnpm install`, `yarn install` or `bun install`, chosen from the lock file, in the folder that holds it.

## Checking without the window

```bash
python3 linux/showstack-report.py
```

prints the tools and servers ShowStack would show after a fresh scan, which is handy after changing `showstack.json`,
the catalog, or a project.

## Settings and state

`~/.config/showstack/showstack.json` holds the same options as on Windows (see [[Settings]]); `~` and `$HOME`-style
variables expand in paths. Everything else ShowStack writes is in `~/.local/state/showstack`: `inventory.json`,
`started.json`, `hidden.json`, `widget.json`, `widget.log` and the server logs. (`$XDG_CONFIG_HOME` and
`$XDG_STATE_HOME` are honoured when set.) Deleting the state folder resets ShowStack; it rebuilds everything on the
next start.

## Updating

Replace the files with the new version (or `git pull`). Your settings live in `~/.config/showstack`, outside the
folder, so an update never touches them. Close and reopen ShowStack afterwards. If the folder moved, run
`bash linux/install.sh` again so the menu entry points at the new place.

## Uninstalling

1. Close ShowStack.
2. Delete `~/.local/share/applications/showstack.desktop` and the `showstack.desktop` file on your desktop (and
   `~/.config/autostart/showstack.desktop` if you used `--startup`).
3. Delete the ShowStack folder.
4. Optionally delete `~/.config/showstack` (settings) and `~/.local/state/showstack` (saved scan, window position,
   server logs).

ShowStack adds no services, system files or firewall rules, so there is nothing else to remove.

## Notes

- The window has rounded corners only under a compositing window manager; otherwise it is square. Everything else
  works the same.
- Remembering the window position needs X11, which Mint uses.
- When started from a terminal, Python prints `DeprecationWarning: Gtk.Window.set_wmclass is deprecated`. It is
  harmless: that call names the window so the panel groups it under the ShowStack icon.
