# Set up Claude Code for your session

Your interviewer gives you three values:

- `<ENDPOINT>`: the address of the model gateway
- `<KEY>`: your key for it, valid for a few hours
- `<MODEL>`: the model name to use

Treat the key like a password. Don't share it, commit it, or paste it into a public place. It stops working when it expires or when your interviewer revokes it.

## 1. Install Claude Code

You need Node.js 18 or newer. Then:

```bash
npm install -g @anthropic-ai/claude-code
```

Check it worked with `claude --version`. The official install guide is at <https://docs.claude.com/en/docs/claude-code/setup>.

## 2. Point Claude Code at the gateway

**Every call on your key is traced, and the prompt is part of it.** Claude Code puts your working folder, your project files it reads and your own memory and settings into its prompts. So start it in an **empty folder**, with a **fresh `CLAUDE_CONFIG_DIR`** (the folder where Claude Code keeps its own settings and memory). Then none of your own files or notes are in a prompt, and the trace holds only what you do in this session.

Set these in the terminal you'll work in, replacing the placeholders with the values you were given.

macOS or Linux (bash or zsh):

```bash
cd "$(mktemp -d)"                       # an empty folder for this session
export CLAUDE_CONFIG_DIR="$(mktemp -d)" # a fresh Claude Code settings folder
export ANTHROPIC_BASE_URL=<ENDPOINT>
export ANTHROPIC_AUTH_TOKEN=<KEY>
export ANTHROPIC_MODEL=<MODEL>
export ANTHROPIC_DEFAULT_HAIKU_MODEL=<MODEL>
export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1
claude
```

Windows (PowerShell):

```powershell
$work = New-Item -ItemType Directory -Path (Join-Path $env:TEMP "claude-key-$([guid]::NewGuid())")   # an empty folder for this session
Set-Location $work
$env:CLAUDE_CONFIG_DIR = (New-Item -ItemType Directory -Path "$($work.FullName)-config").FullName    # a fresh Claude Code settings folder
$env:ANTHROPIC_BASE_URL = "<ENDPOINT>"
$env:ANTHROPIC_AUTH_TOKEN = "<KEY>"
$env:ANTHROPIC_MODEL = "<MODEL>"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "<MODEL>"
$env:CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS = "1"
claude
```

What each one does:

- `cd` into a new empty folder, and `CLAUDE_CONFIG_DIR` pointing at a new empty folder, keep your own files, memory and settings out of the session. Put your work files in the empty folder yourself, only the ones you want in a prompt.
- `ANTHROPIC_BASE_URL` sends Claude Code's requests to the gateway instead of the default service.
- `ANTHROPIC_AUTH_TOKEN` is your key.
- `ANTHROPIC_MODEL` is the model for your session. `ANTHROPIC_DEFAULT_HAIKU_MODEL` points Claude Code's small background requests at the same model, so they don't ask for one your key can't use.
- `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` turns off Claude Code's experimental features for this session. Some gateways refuse them, and every turn would then start with a failed request.

These settings last only for that terminal window. Open a new window and you set them again.

## 3. Check it works

In the Claude Code session, ask something small, for example `write a function that reverses a string, and a test for it`. You should get an answer within a few seconds.

If it doesn't work:

| What you see | What it usually means |
|---|---|
| `401` or "authentication" | The key is wrong, has expired, or was revoked. Check you copied all of it; ask for a new one if it expired. Claude Code retries a `401` several times before it gives up, so this can take about a minute to show. |
| `403` or "not allowed" for a model | Your key can't use that model. Check `<MODEL>` is exactly the name you were given. |
| `429` | Too many requests at once. Wait a moment and try again. |
| "budget" or "spend" exceeded | The key reached its spending cap. Ask your interviewer. |
| Can't connect | Check `<ENDPOINT>` is exactly as given, including `https://`. |

## 4. When you're done

Close the terminal; the settings go with it. The two empty folders can be deleted. The key expires on its own a few hours after it was made.
