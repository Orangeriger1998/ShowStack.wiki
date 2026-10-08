# Local AI models

If you run large language models on your own computer, ShowStack shows both halves: the **LLM software you have
installed**, and whether its **model server is running and on which port**, with a button to start or restart it.

## The software: tool boxes

These appear in the Tools area when installed, with their version on hover:

| Tool | Found by |
|---|---|
| Ollama | `ollama` on PATH, or `%LOCALAPPDATA%\Programs\Ollama\ollama.exe` |
| LM Studio | `%LOCALAPPDATA%\Programs\LM Studio\LM Studio.exe` (click the box to open it) |
| llama.cpp | `llama-server` or `llama-cli` on PATH |

The AI coding tools (Claude Code, Codex CLI, Gemini CLI, Copilot CLI, Aider) are listed the same way. Add any of them to
`requiredTools` in [[Settings]] to be warned, in red, if it goes missing; Ollama and LM Studio can then be installed from
their box with winget.

## The model server: a row with a light and a button

Register the server once and it gets its own project group, just like a web app:

```
 [folder] (green) v Local LLM   1 of 1 running
     [folder] (green) ollama   Running (PID 5120) - port 11434 - .claude\launch.json   [Restart]
```

1. In the folder where you keep your models (for example `D:\LLM`), create `.claude\launch.json`:
   ```json
   {
     "version": "0.0.1",
     "configurations": [
       {
         "name": "ollama",
         "runtimeExecutable": "C:\\Users\\<you>\\AppData\\Local\\Programs\\Ollama\\ollama.exe",
         "runtimeArgs": ["serve"],
         "port": 11434
       }
     ]
   }
   ```
   For llama.cpp, use `llama-server` with `["-m", "D:\\LLM\\model.gguf", "--port", "8081"]` and `"port": 8081`.
2. Make sure ShowStack searches that folder: add it (or its parent) to `projectRoots`, or open it once in Claude Code.
3. Optionally give the group a friendly name with `titles`:
   ```json
   "titles": { "D:\\LLM": "Local LLM" }
   ```
4. Click **CHECK STATUS**.

You then get:

- a green light and *Running (PID ...) - port 11434* while the model server is up, whoever started it: ShowStack, a
  terminal, or Ollama's tray app (which runs the same `ollama serve`);
- **Start** when it is stopped, and **Restart** when it is running;
- the server name as a link: `http://localhost:11434` answers *Ollama is running*;
- the folder icon, which opens your models folder.

Because it is a registered server, **RESTART ALL** starts it too, and if another program ever takes port 11434 the row
turns red.

Good to know:

- Restarting stops the running `ollama serve` and starts a fresh one, which unloads any model in memory; the next
  request loads it again.
- Ollama's tray app keeps its own server running. If you prefer ShowStack to manage the server, quit the tray app first,
  so the two don't compete for the port.

## Without registering

Even without a launch file, a running model server shows up under **Other local servers**, with its port and command
line, so you can see that it is up and open it. That covers Ollama, LM Studio's server, `llama-server` (llama.cpp) and
KoboldCpp, as well as Python- or Node-based front ends such as Open WebUI. These rows have no buttons, because ShowStack
doesn't know how you want them started.

## Common ports

| Server | Default port |
|---|---|
| Ollama | 11434 |
| LM Studio (local server) | 1234 |
| llama.cpp `llama-server` | 8080 |
| KoboldCpp | 5001 |
| Open WebUI | 8080 (pip install) or 3000 (Docker) |

Several of these share 8080. If two of them do, give one an explicit `--port`.

## What ShowStack does not do

It only checks that the server's port is open and which process holds it. It does not call the model's API, list or
load models, send prompts, or read your model files. See [[Privacy and Safety|Privacy-and-Safety]].
