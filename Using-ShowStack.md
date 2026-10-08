# Using ShowStack

<img src="https://raw.githubusercontent.com/Orangeriger1998/ShowStack/main/assets/screenshots/main.png" width="400" align="right" alt="ShowStack main window">

ShowStack is one small window that stays on top of your other windows. Drag it by its title area; it reopens where you
left it. Only one copy runs at a time.

## The lights

| Light | On a tool | On a server or service |
|---|---|---|
| Green | Installed and reports its version | Running |
| Yellow | Installed but did not report a version, or optional and missing | Stopped, starting, or needs a step you can take (Install packages, start Docker) |
| Red | A required tool is missing | A real problem: a Claude-registered server's port is held by another program, or Docker cannot start |

## The window, top to bottom

**Folding.** Every section heading (TOOLS, SERVICES, SERVERS, OTHER LOCAL SERVERS) and every project has the same
arrow at its far left: **&#9662;** open, **&#9656;** folded. Click the heading to fold or unfold it. A folded heading
still shows a summary, such as *(25 found, 1 need a look)* or *(2 of 28 running)*. ShowStack remembers which sections
you folded, the **All | Running** choice and the window position the next time it opens.

### Header

The ShowStack icon (also on the taskbar), the name, and a summary such as *Checked 2:04 PM - 24 tools, 2 of 8 servers running*, plus
*N need attention* when something is red. The **-** button minimizes, the **x** button closes.

### Splash

When ShowStack opens, and when you click **Rescan tools**, the lists are replaced by the ShowStack artwork and
*Searching for tools and servers...* until the search finishes.

<p align="center"><img src="https://raw.githubusercontent.com/Orangeriger1998/ShowStack/main/assets/screenshots/splash.png" width="360" alt="ShowStack splash screen"></p>

### Tools

A small box for each developer tool found on the computer. Hover a box to see its version, category and location.

- Click **Git Bash**, **VS Code**, **Visual Studio** and other apps to open them.
- A red box is a required tool that is missing. Click it, confirm, and ShowStack installs it in a window you can
  watch.
- Click the **TOOLS** heading to fold the boxes away when you don't need them.
- **Rescan tools** (top right) looks again. Tools are scanned on the first run and whenever you click this; install
  or remove a tool, then rescan.

See [[How Tools Are Found|How-Tools-Are-Found]].

### Services

**Docker**: green when the engine runs; yellow with **Start** when Docker Desktop is installed but stopped (Start
launches it and waits up to two minutes); yellow *starting* while it boots; red when Docker Desktop cannot start (see
[[Troubleshooting]]). The row only appears when Docker is installed.

### Servers

Every localhost server ShowStack found in your project code, grouped by project.

The **All | Running** switch next to the SERVERS heading chooses what is listed:

- **All**: every project, each folded or open as you left it;
- **Running**: only projects with something running (or a problem), opened, showing only those servers. A line at
  the bottom says how many idle projects are hidden.

The switch only changes the view. It never starts or stops anything.

<p align="center"><img src="https://raw.githubusercontent.com/Orangeriger1998/ShowStack/main/assets/screenshots/running.png" width="400" alt="ShowStack with the tools folded and the Running view selected"></p>
<p align="center"><i>Tools and Other local servers folded, Running selected: only what is up is listed.</i></p>

**Project rows** (bold, with the arrow at the left):

- click the row to open or fold it. A project opens by default when one of its servers is running, has a
  problem, or was registered by Claude Code;
- the light is green if anything in it runs, red if anything has a problem, otherwise yellow;
- *2 of 3 running* counts its servers;
- the **folder icon** opens the project folder in File Explorer. This is the folder to delete if you want the whole
  project gone.

**Server rows**:

| Part | What it does |
|---|---|
| Folder icon | Opens the folder with that server's code |
| Light | Its state (see above) |
| Name (blue) | Opens `http://localhost:<port>` in your browser |
| Detail | State, port, and the file it was found in, e.g. *Stopped - port 5173 - package.json "dev"* |
| Button | **Start**, **Restart** or **Install** |

What the detail text means:

| Detail | Meaning | Button |
|---|---|---|
| Running (PID 1234) | The process on its port is this server | Restart |
| Running (PID 1234, probably this one) | The port is held by the right kind of program and no other known server uses that port | Restart |
| Stopped | Nothing is on its port | Start |
| (port picked by ShowStack) | The code only reads a `PORT` variable; ShowStack gave it a fixed port and sets `PORT` when starting it | Start |
| Packages not installed for Windows | `node_modules` is missing, or was installed on Linux/WSL (no Windows launchers) | Install |
| Port N is in use by node.exe | Another program, often another project's server on the same default port, holds the port | none |
| Needs Docker | A compose service, and Docker is not running | none |

**Right-click a server** to *Hide from list* (for copies and old experiments) or *Open folder*. When servers are
hidden, the SERVERS heading says how many; right-click the heading and choose *Show hidden servers again*.

### Other local servers

Programs from developer runtimes (Node, Python, .NET, Java, Bun, Deno, Ruby, PHP...) and local model servers (Ollama,
LM Studio, llama.cpp, KoboldCpp) that are listening on a port but do not belong to any server ShowStack knows. To give
a model server its own row with Start and Restart, see [[Local AI Models|Local-AI-Models]]. Click one to open it in the browser. ShowStack offers no buttons here,
because it does not know how to start them.

## The buttons

| Button | What it does |
|---|---|
| **CHECK STATUS** | Looks for new, changed or removed servers in your project code, then checks what is running (a few seconds). It also runs automatically every time ShowStack opens |
| **RESTART ALL** | Starts Docker if it is stopped; starts or restarts every server registered by Claude Code; restarts every other server that is currently running. Stopped servers that Claude Code did not register are left alone |
| **Rescan tools** | Looks again for installed developer tools |

While something runs, the buttons dim and a line at the bottom says what is happening. If something fails, the reason
appears there in red, for example the last lines of a server's error log.

## Installing a project's packages

A yellow **Install** button means the project's packages are missing. Click it: a console window opens in the project
folder and runs the right command for that project (`npm install`, `pnpm install`, `yarn install` or `bun install`,
chosen from its lock file). When it finishes, press Enter to close it; ShowStack checks again and the row should offer
**Start**.
