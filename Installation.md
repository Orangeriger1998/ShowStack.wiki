# Installation

This page covers Windows. For Linux Mint see [[Linux]]; the short version is `bash linux/install.sh` in the extracted
folder.

## Requirements

- Windows 10 or 11.
- Windows PowerShell 5.1 and .NET Framework 4.x with WPF. Both ship with Windows; nothing to add.
- No admin rights.

Optional, only for the features that use them: Docker Desktop (compose servers), winget (installing missing tools;
included with current Windows), and Node.js / Python for the projects you want to run.

## Install

1. Get the files: **Code > Download ZIP** on the repository page and extract it to a permanent folder (for example
   `C:\Tools\ShowStack`), or:
   ```powershell
   git clone https://github.com/Orangeriger1998/ShowStack.git
   ```
2. In that folder, run:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File Install.ps1
   ```
   To also open ShowStack every time you sign in to Windows:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File Install.ps1 -Startup
   ```
3. Double-click **ShowStack** on your desktop.

`Install.ps1` does three things and nothing else:

- removes Windows' "downloaded from the internet" mark from the files in the ShowStack folder (`Unblock-File`), so the
  launcher does not show a security prompt;
- creates a **ShowStack** shortcut on your desktop that runs `wscript.exe ShowStack.vbs` with the ShowStack icon;
- with `-Startup`, creates the same shortcut in your Startup folder.

`ShowStack.vbs` only starts `powershell.exe -STA -ExecutionPolicy Bypass -WindowStyle Hidden -File ShowStack.ps1`, so
no console window flashes up. The execution-policy bypass applies to that one process; your system policy is not
changed.

## First run

The first time ShowStack opens it:

1. creates `showstack.json` next to the app with default settings (see [[Settings]]);
2. shows the splash screen while it looks for installed tools and for servers in your project folders
   (typically 5 to 15 seconds);
3. saves what it found, so later starts open straight onto the saved tool list and only re-check servers.

If it finds no servers, point it at your code: edit `projectRoots` in `showstack.json` and click **CHECK STATUS**.

## Updating

Replace the files with the new version (or `git pull`). Keep your `showstack.json`; it is not part of the repository,
so an update never overwrites it. Close and reopen ShowStack afterwards. On Linux the settings live outside the folder,
in `~/.config/showstack`, so the same applies.

## Uninstalling

1. Close ShowStack.
2. Delete the **ShowStack** shortcut from your desktop (and from `shell:startup` if you used `-Startup`).
3. Delete the ShowStack folder.
4. Optionally delete its state folder, `%LOCALAPPDATA%\ShowStack` (saved scan, window position, server logs).

ShowStack adds no registry entries, services, scheduled tasks or firewall rules, so there is nothing else to remove.

On Linux, delete the two `showstack.desktop` files, the folder, and optionally `~/.config/showstack` and
`~/.local/state/showstack`; see [[Linux]].
