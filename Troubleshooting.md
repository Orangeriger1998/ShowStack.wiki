# Troubleshooting

## ShowStack does not open

- It may already be open: only one copy runs. Look for it on the taskbar; it may be minimized.
- Look in `%LOCALAPPDATA%\ShowStack\widget.log` for an error.
- Run it from a console to see errors directly:
  ```powershell
  powershell -NoProfile -STA -ExecutionPolicy Bypass -File ShowStack.ps1
  ```
- If Windows warns about the launcher, run `Install.ps1` again; it unblocks the downloaded files.
- On Linux, run `python3 linux/showstack.py` from a terminal. *No module named gi* or *Gtk* means the GTK bindings are
  missing: `sudo apt install python3-gi gir1.2-gtk-3.0`. The log is `~/.local/state/showstack/widget.log`.

## The window is off-screen, or a section seems empty

A section with a **&#9656;** arrow is folded; click its heading. If SERVERS shows only a few projects, the switch is
on **Running**; choose **All**. To reset the window completely, delete `%LOCALAPPDATA%\ShowStack\widget.json`
(`~/.local/state/showstack/widget.json` on Linux) and reopen ShowStack: it starts at the top-right corner with every
section open.

## My project is missing

1. Is its folder inside one of your `projectRoots`, or a folder Claude Code has opened? See [[Settings]]. On Linux,
   if nothing at all is found, `projectRoots` does not include your code folder: the defaults are `~/Projects`,
   `~/projects`, `~/dev`, `~/code`, `~/src`, `~/repos`, `~/git`, `~/workspace` and a few more.
2. Is it deeper than `scanDepth` (default 5) below the root? Raise it, or add the project's parent as a root.
3. Is it in a skipped folder (a name starting with `.`, `*backup*`, `*archive*`, anything in `AppData`, or on Linux
   under `~/.config`, `~/.local` or `~/.cache`)? See [[How Servers Are Found|How-Servers-Are-Found]].
4. Did you hide it? Right-click the SERVERS heading and choose *Show hidden servers again*.
5. Does its start script use Linux shell syntax (`export X=...`)? Those are skipped; add a Windows-friendly script or
   a `.claude\launch.json` entry. On Linux it is the other way round: scripts written for the Windows shell
   (`set X=...`) are skipped.
6. Click **CHECK STATUS** after changing anything.

## A server shows Install

Its packages are not installed, or were installed on Linux/WSL or in an online IDE (which leaves no Windows
launchers). On Linux it means `node_modules/.bin/<program>` is missing. Click **Install**, let the window finish, press
Enter, and the row should offer **Start**.

## "did not start on port N"

The server exited or never opened its port within 60 seconds. The red message shows the last lines of its log; the
full output is in `%LOCALAPPDATA%\ShowStack\<project>-<server>.err.log` and `.out.log` (`~/.local/state/showstack` on
Linux). Common causes:

- it needs settings from a `.env` file or environment variables (database URL, API keys);
- it needs a build step first (`npm run build`);
- the port was picked by ShowStack (the code only reads `PORT`) but the server ignores `PORT`. Pin the right port with
  `ports` in [[Settings]], or add `--port` to its script.

## "Port N is in use by ..."

Another program holds that port, very often another project's server using the same default (several Vite projects
all want 5173). Stop the other one first, or give each project its own port (`--port` in its script, `server.port` in
`vite.config`, or `ports` in [[Settings]]). ShowStack will not stop a program it cannot tie to the server.

## A tool is installed but missing, or shows yellow

- Click **Rescan tools**.
- If it is installed somewhere unusual and not on `PATH`, add its location to `paths` with a `tools` entry in
  [[Settings]]. On Linux, a tool that only your `.bashrc` adds to `PATH` is still found, because ShowStack reads the
  login shell's `PATH`.
- Yellow means it was found but did not report a version. Hover the box to see what it printed. Example: `.NET` with
  only the runtime installed and no SDK.

## Docker is red: stale socket files

Docker Desktop leaves socket files in `%LOCALAPPDATA%\Docker\run` after an unclean shutdown, and then crashes on start
with *"initializing Inference manager ... The file cannot be accessed by the system"*. These files cannot be deleted
normally. With Docker Desktop closed, rename the folder (Docker creates a new one), or restart Windows:

```powershell
Rename-Item "$env:LOCALAPPDATA\Docker\run" run.stale
```

Do **not** click *Reset to factory defaults* in Docker's error dialog; that erases your images, containers and volumes
and does not fix this.

## Docker is red on Linux: permission denied

The engine is running, but your user may not use it. Run `sudo usermod -aG docker $USER`, then sign out and in. When
Docker is stopped, **Start** on the system service asks for your password through a pkexec dialog; cancelling it leaves
Docker stopped and shows the reason in red.

## The window has square corners on Linux

Rounded corners need a compositing window manager. Cinnamon, MATE and Xfce compositors are on by default; with
compositing off the window is square, and everything else works the same.

## Start everything fresh

Close ShowStack and delete `%LOCALAPPDATA%\ShowStack` (`~/.local/state/showstack` on Linux). Your `showstack.json`
settings are kept; the next start scans everything again.
