# xibe

**An agent harness for your terminal.** Ready to type in 47 ms, 21 MB of memory while idle.<br>
One small native binary. Use the Claude, ChatGPT or Copilot plan you already pay for, or any model, even local.<br>
<sub>Pronounced X-I-B-E.</sub>

<p>
  <img src="https://xibe.ai/xibe.gif" alt="xibe fixing a failing test: plan, map the repo, run the tests, search, read, send a subagent, edit, patch, write a test, re-run, review" width="780" />
  <br><sub>A real session with the current release, replayed from the terminal.</sub>
</p>

> **xibe was agentty.** Same program, new name. Your `~/.agentty` is moved to `~/.xibe` the first
> time xibe runs (the old path stays as a link), `$AGENTTY_*` variables and `.agentty/` project
> folders are still read, and the `agentty` command still works. Nothing to do. Details in the
> changelog.

## What it is

The model decides what to do; the **harness** is everything around it: the tools it can call, the
sandbox they run in, what goes into its context, which model handles which turn, and the interface
you steer it from. xibe is that harness, written in C++26 and shipped as a single static binary.

- **One small binary.** About 23 MB on Linux (larger on macOS), starts in milliseconds, no Node,
  Python or Electron, no `npm install`. Download it and run it.
- **Any model.** Sign in with the Claude Pro/Max, ChatGPT, GitHub Copilot or Kimi plan you already
  have, use an API key for OpenAI, DeepSeek, Gemini, Grok, Mistral, Groq, OpenRouter and more, or run
  a local model through Ollama. Switch mid-thread with `^P` and `^/`.
- **Sandboxed by default.** Every shell command runs behind a wall the operating system enforces;
  your `~/.ssh`, `~/.aws` and `.env` files are masked.
- **Frugal with context.** A local retrieval engine finds the code that matters instead of pasting
  whole files, so turns stay small and cheap.
- **Everywhere you work.** In the terminal, inside Zed or JetBrains over ACP, as an MCP server, in
  scripts and CI, or on an air-gapped machine over SSH.
- **Open source (MIT).**

## Benchmarks

What each harness costs you before the model does any work. Same machine, fresh install, no
login, runs interleaved across tools; median of 10 launches (30 for `--version`).

| | ready to type | idle memory | on disk, with runtime | `--version` |
|---|---:|---:|---:|---:|
| **xibe** 0.9.51 | **47 ms** | **21 MB** | **23 MB** | **2.6 ms** |
| jcode 0.99.1 | 56 ms | 106 MB | 163 MB | 17 ms |
| Codex CLI 0.167.0 | 402 ms | 152 MB | 536 MB | 77 ms |
| Claude Code 2.1.319 | 635 ms | 152 MB | 325 MB | 14 ms |
| Aider 0.86.2 | 1.0 s | 74 MB | 653 MB | 1.1 s |
| Gemini CLI 0.67.0 | 3.0 s | 441 MB | 197 MB | 2.6 s |
| opencode 1.19.5 | 5.2 s | 651 MB | 409 MB | 0.8 s |

<sub>Measured 2026-11-08 on an Intel i5-6200U (4 threads, 16 GB), Linux. "Ready to type" is the time
until the first prompt is fully drawn, read from the rendered terminal. xibe and jcode launch
within the same range; call that a tie. On macOS the numbers differ: an
independent run of 0.9.81 on an Apple M2 measured 81 ms ready to type, 42 MB idle, a 48 MB
binary and 70 ms for <code>--version</code> (Claude Code: 826 ms, 121 MB; Codex CLI: 382 ms).</sub>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [xibe-x64.7z](../../releases) | Run installer → launch xibe |
| **Linux x64** | [xibe-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [xibe-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Getting started

```bash
cd your-project
xibe
```

The first launch asks how to connect: sign in with **Claude Pro/Max, ChatGPT, GitHub Copilot or
Kimi** (no API key), paste an API key, or pick a local Ollama model. Then type a request and press
`Enter`.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Fast all the way through
A prompt on screen in under 50 ms. Independent tool calls run in parallel, and read-only tools
start while the model is still writing, so tool-heavy turns finish sooner.

### Any model, any plan
Subscriptions you already pay for, API keys for ten more providers, any OpenAI-compatible
endpoint, or local Ollama. One model picker across every provider you're signed into. [Providers ↓](#providers)

### Sandboxed by default
Shell and build commands run inside **claybin**: seccomp, Landlock and cgroups on Linux, seatbelt
on macOS, AppContainer and job objects on Windows. Credential files are masked, file tools refuse
paths outside your workspace, and network goes through a proxy that refuses your LAN, `localhost`
and cloud metadata. Turn it off with `--sandbox off`.

### Air-gapped mode
`xibe airgap user@host` runs a session on a machine with no internet; your laptop relays the
traffic over SSH with TLS pinned end to end.

</td>
<td width="50%" valign="top">

### A full tool suite
read · edit · write · apply_patch · shell · grep · glob · outline · find_definition · repo_map ·
git · test · diagnostics · web · search_code · search_docs · task · todo · remember — each with a
purpose-built widget in the UI.

### Learns your codebase
A fully local retrieval engine: `search_code` over your repo, `search_docs` over your docs,
skills and memory. Keyword search works out of the box; `ollama pull nomic-embed-text` adds
meaning-based search. Agent Skills in Claude Code's format, and `remember` / `forget` across
sessions.

### Smart Mode
A flagship model plans; cheaper models do the legwork. Effort scales to each turn, and the router
learns your repo across sessions. Off is a strict no-op.

### Scripts and CI
`xibe run "fix the failing test"` runs one prompt with tools and prints the answer. `--json`,
`--timeout`, `--events jsonl`, clear exit codes, and `--read-only --no-network` for untrusted
code. `--print --output-format json|stream-json` speaks Claude Code's headless format, and
`xibe prompt` shows what a request carries.

</td>
</tr>
</table>

## Providers

Sign in with a subscription you already have:

```bash
xibe login        # → Claude Pro/Max · ChatGPT (Plus/Pro) · GitHub Copilot · Kimi
```

Or point it at any of these:

| `--provider` | What | Key |
|---|---|---|
| `anthropic` | Claude (the default): API key or Pro/Max sign-in | `xibe login` |
| `chatgpt` | Codex models with your ChatGPT plan | `xibe login` |
| `copilot` | GitHub Copilot models | `xibe login` |
| `kimi` | Kimi K2 models | `xibe login` |
| `openai` | GPT and o-series | `OPENAI_API_KEY` |
| `deepseek` | DeepSeek V4 (chat and reasoner) | `DEEPSEEK_API_KEY` |
| `gemini` | Google Gemini | `GEMINI_API_KEY` |
| `xai` | xAI Grok | `XAI_API_KEY` |
| `mistral` | Mistral, Codestral, Magistral | `MISTRAL_API_KEY` |
| `groq` | Llama, Mixtral, Kimi on Groq LPUs | `GROQ_API_KEY` |
| `cerebras` | Wafer-scale inference | `CEREBRAS_API_KEY` |
| `together` | Open models on together.ai | `TOGETHER_API_KEY` |
| `fireworks` | Open models on fireworks.ai | `FIREWORKS_API_KEY` |
| `openrouter` | Any model via openrouter.ai | `OPENROUTER_API_KEY` |
| `ollama` | Local models on `localhost:11434` | none |
| `host:port` | Any OpenAI-compatible server (llama.cpp, vLLM, LM Studio…) | optional |

```bash
xibe --provider ollama -m qwen2.5-coder        # local, no key, no cloud
xibe --provider deepseek -m deepseek-v4-pro
xibe --provider openrouter                     # pick any model in-app
```

`--provider` persists. Inside a thread, `^P` switches provider and `^/` switches model, with no
restart. Behind a gateway, `--auth-header X-API-Key` sends the key under a custom header.

## Keys

| Key | Action | Key | Action |
|-----|--------|-----|--------|
| `Enter` | Send / queue | `^K` | Command palette |
| `Esc` | Cancel / reject | `^J` | Thread list |
| `S-Tab` | Cycle permission profile | `^P` | Provider picker |
| `Alt+Enter` | Newline | `^/` | Model picker |
| `^B` | Loop: resend until off | `^N` | New thread |
| `^G` | Run a code block | `^S` | Smart Mode |
| `^R` | Review changes | `^T` | Plan / todo |
| `^O` | Tool outputs | `^U` | Read thinking (empty composer) |
| `^L` | Stats | `^E` | Expand composer |
| `^C` | Quit | `Alt+←/→` | Cycle threads |

The composer is a readline-style editor (`^W`, `Alt+D`, `^Z`, `/` `@` `#` pickers, image paste).

## More

- **Air-gapped hosts:** `xibe airgap --setup user@host` once, then `xibe airgap user@host`.
- **Zed, JetBrains (ACP):** `xibe acp`. Zed setting below.
- **MCP, both ways:** `xibe mcp-serve` exposes the native tools; servers in `.xibe/mcp.json`
  join them; `xibe mcp import` copies yours from another tool.
- **Loop a prompt (`^B`):** resends after every turn until you press `^B` again, with backoff on
  errors and a `⟳ LOOP ×N` chip so it never looks idle.
- **Run code blocks (`^G`):** runs a block from the last reply on your real terminal, then lets you
  attach the output.
- **Agent Skills:** drop a `SKILL.md` in `.xibe/skills/` (Claude Code's format works).

```json
{ "agent_servers": { "xibe": { "command": "xibe", "args": ["acp"] } } }
```

## License

MIT.
