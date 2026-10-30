<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Orangeriger1998/ShowStack/main/assets/hero-dark.png">
    <img src="https://raw.githubusercontent.com/Orangeriger1998/ShowStack/main/assets/hero-light.png" width="520" alt="ShowStack: a developer at a glowing laptop">
  </picture>
</p>

# ShowStack

**Your whole local dev stack in one small window.**

ShowStack is a floating, always-on-top widget for Windows 10 and 11, and for Linux Mint. It looks at your computer
and your project folders and shows, in one place:

- every **developer tool** you have installed (languages, package managers, Git, Docker, cloud CLIs, databases,
  editors, AI coding tools) with its version;
- **Docker**, and whether its engine is running;
- your **local AI models**: Ollama, LM Studio or llama.cpp installed, and whether the model server is up and on
  which port, with Start and Restart;
- every **localhost server your code can start**, grouped by project, with a light that says whether it is running
  and a button to start, restart or set it up;
- any **other dev server** listening on a port that it does not recognise;
- **where each project lives**, one click away in File Explorer or your file manager;
- and, with one click, **a complete report of all of it** on your clipboard, ready to paste into an AI assistant, an
  issue or a document.

<p align="center"><img src="https://raw.githubusercontent.com/Orangeriger1998/ShowStack/main/assets/screenshots/main.png" width="430" alt="ShowStack main window"></p>

On Windows it is written in plain Windows PowerShell 5.1 with WPF, both of which come with Windows. On Linux Mint it
is plain Python 3 and GTK 3, which Mint ships with (see [[Linux]]). Either way there is nothing to install besides the
folder itself, it needs no admin rights, and it never talks to the internet unless you ask it to install a tool.

## Who it is for

People who have many projects on one machine and lose track of them: the Vite site from last month, a FastAPI service,
a docker-compose database, five copies of a template, and the dev servers an AI coding assistant started in the
background. ShowStack answers "what do I have, what is running, how do I start it, and where is it?" without a
terminal.

## In this wiki

| Page | What it covers |
|---|---|
| [[Installation]] | Requirements, installing, updating, uninstalling on Windows |
| [[Linux]] | ShowStack on Linux Mint: installing, and what is different underneath |
| [[Using ShowStack|Using-ShowStack]] | A tour of the window: lights, buttons, groups, menus |
| [[How Tools Are Found|How-Tools-Are-Found]] | The tool catalog, how versions are read, required tools, installing |
| [[How Servers Are Found|How-Servers-Are-Found]] | Which folders are scanned, what files are read, ports, start/restart rules |
| [[Settings]] | Every option in `showstack.json`, and where ShowStack keeps its state |
| [[Claude Code|Claude-Code]] | How ShowStack works with Claude Code's preview servers and project list |
| [[Local AI Models|Local-AI-Models]] | Showing Ollama, LM Studio and llama.cpp, and starting or restarting the model server |
| [[Privacy and Safety|Privacy-and-Safety]] | Exactly what it reads, writes, runs, stops and never touches |
| [[Troubleshooting]] | Common problems and fixes |

## At a glance

| | |
|---|---|
| Platform | Windows 10 / 11 (PowerShell 5.1 + WPF, built in); Linux Mint 20 or later, or any desktop with Python 3.8+ and GTK 3 (built in on Mint) |
| Install | Windows: copy the folder, run `Install.ps1`. Linux: copy the folder, run `bash linux/install.sh` |
| Network | None, except installs you confirm |
| Detects | 99 tools on Windows and 105 on Linux, including Ollama, LM Studio, llama.cpp, Typst and Tectonic; local model servers (Ollama, LM Studio, llama.cpp, KoboldCpp); Vite, Next.js, Nuxt, Astro, Angular, CRA, webpack, Storybook, Wrangler, Expo, Node/tsx servers, Django, uvicorn/FastAPI, Flask, aiohttp, `http.server`, docker-compose, ASP.NET, Claude Code `launch.json` |
| License | MIT |
