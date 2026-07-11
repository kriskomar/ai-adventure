# Local / hybrid LLM coding on the M4 Max (48GB)

Goal: run most coding work through a **local** model on the Mac (free, private, offline),
and keep cloud Claude (`claude --resume`) only for the gnarly long-horizon stuff.

> ⚠️ Model + tool specifics move monthly; this is a snapshot (~early 2026). Two live
> sources of truth: **Aider's leaderboard** (ranks models on real code-edit accuracy) and
> **ollama.com/library** (current model tags/sizes). Verify before committing.

---

## The two pieces of software

1. **Ollama** — the engine. Runs the model, serves a local API. Background daemon; you forget it exists.
2. **Aider** — the CLI. Your `claude` analog: terminal, git-native, chats + edits + auto-commits.

### Install (brew)
```bash
# 1. Ollama (real brew formula) — install + run as a login service
brew install ollama
brew services start ollama            # starts now + on every login

# 2. Aider — via pipx (PyPI-fresh, isolated venv; stays current on a fast-moving tool)
brew install pipx
pipx install aider-chat
pipx ensurepath             # puts ~/.local/bin (the `aider` command) on PATH; restart your shell after
#   upgrade anytime:  pipx upgrade aider-chat
#   equivalent (also PyPI-fresh):  brew install uv  &&  uv tool install aider-chat
#   simpler alt:      brew install aider  (fine, but the homebrew formula can lag PyPI when
#                     aider ships fast; as of 2026-07-10 all three were identical at 0.86.2)
```

### One-time config
```bash
# tell aider where Ollama lives (add to ~/.zshrc)
echo 'export OLLAMA_API_BASE=http://127.0.0.1:11434' >> ~/.zshrc && source ~/.zshrc

# set a default model so you never retype it — ~/.aider.conf.yml
cat > ~/.aider.conf.yml <<'YML'
model: ollama/qwen2.5-coder:32b
YML
```

---

## Model menu (pick by job; 48GB fits everything up to ~70B, tightly)

Rough Claude-tier feel is a loose analogy, not a spec, and open 32B *coders* often
punch near much bigger general models on code specifically.

| Model (ollama tag) | ~Disk (Q4) | Claude-tier feel | Best for |
|---|---|---|---|
| `qwen2.5-coder:7b` | ~4.7 GB | **Haiku-ish** | fast greps, renames, boilerplate, autocomplete-tier edits |
| `qwen2.5-coder:14b` | ~9 GB | Haiku+ | same, a notch smarter, still snappy |
| `phi4` (~14B) | ~9 GB | Haiku+ | small but punchy reasoner; good general small model |
| `deepseek-coder-v2:16b` (MoE) | ~9 GB | Haiku→Sonnet | efficient coder, only fires part of the net per token |
| `codestral:22b` | ~13 GB | Sonnet-ish | solid dedicated coding model (Mistral) |
| **`qwen2.5-coder:32b`** ⭐ | **~20 GB** | **Sonnet-ish** | **daily driver.** Best ~32B coder; sweet spot for 48GB (leaves room for context + apps + the game running) |
| `qwen2.5:32b` (general) | ~20 GB | Sonnet-ish | strong all-rounder when you want reasoning, not just code |
| `deepseek-r1:32b` (reasoning) | ~20 GB | Sonnet, "thinks" | chain-of-thought tuned; better on hard problems, but slower + babbles (you hate that) |
| `llama3.3:70b` | ~40 GB | **Opus-approaching** | best local general reasoning; **tight on 48GB, close other apps + keep context short** |
| `qwen2.5:72b` | ~47 GB | Opus-approaching | as above, barely fits; only with everything else closed |

**Doesn't fit on 48GB (server/API only, listed so you know the ceiling):**
DeepSeek-V3 / full R1 (~671B MoE), Llama 405B. These are the "real frontier open" models;
they need a big box or an API, not your Mac.

### Pull commands
```bash
ollama pull qwen2.5-coder:32b     # ⭐ start here
ollama pull qwen2.5-coder:7b      # fast little sidekick
ollama pull llama3.3:70b          # heavy hitter (close other apps first)
ollama pull deepseek-r1:32b       # reasoning experiment (expect babble)
# list / remove:  ollama list  /  ollama rm <tag>
```

---

## Per machine (two very different boxes)

The menu above assumes the **M4 Max (48GB)**. The **M4 Air (16GB)** is a different story, and it's
also your Subsønic dev + play-test box, so the local model has to share 16GB with the editor + the game.

| Machine | Default model | Notes |
|---|---|---|
| **M4 Max (48GB)** | `qwen2.5-coder:32b` | local carries the load; 70B possible with apps closed |
| **M4 Air (16GB)** | `qwen2.5-coder:7b` (~4.7GB) | fits with headroom, coexists with the game running |

**Air rules:**
- **32B won't fit** (needs ~20GB). Don't pull it there.
- `qwen2.5-coder:14b` (~9GB) is a stretch, only with the game + heavy apps closed and a short context.
- Set **`keep_alive` short** on the Air (`OLLAMA_KEEP_ALIVE=30s`, or `0` to unload after each reply) so
  the model frees RAM the moment you go stress-test the game. Watch memory pressure; the Air is prone to it.
- Honest tilt: on the Air the hybrid leans **toward cloud**. 16GB only hosts a small/weaker model and it's
  your game box, so let the 7B do quick/mechanical stuff and reach for `claude` for anything real.

---

## Model-maker ranking (my honest take, coding-weighted, ~early 2026)

Opinion, not gospel. It's task-dependent and shuffles monthly; a maker's *best current model*
matters more than the maker. You ship commercially, so check licenses too (flagged below).

1. **Alibaba / Qwen** — best open family for local coding right now. Broad size range, coder-tuned
   variants, top quality-per-parameter, mostly Apache-2.0 (commercial-safe). Your daily driver lives here.
2. **DeepSeek** — frontier-level open capability + strong coding/reasoning. Flagship (V3 / R1) is too
   big for 48GB, but the smaller + distilled variants are excellent. Permissive (MIT-ish) licenses.
3. **Meta / Llama** — the ecosystem backbone: best-supported, most reliable, everything works with it;
   a notch behind the top two on raw quality. Read the Llama community license for commercial use.
4. **Mistral** — solid and efficient (Codestral for code), but slipped behind Qwen/DeepSeek on the open
   frontier. ⚠️ Codestral carries a non-production license clause; verify before you ship with it.
5. **Microsoft / Phi** — punches way above its weight at *small* sizes (great fast tier), but makes no
   large models, so a low ceiling. Permissive (MIT).
6. **Google / Gemma** — fine, but generally a notch behind for local use; Google's real strength
   (Gemini) is closed, not something you run.

**Separate tier (does NOT run on your Mac):** the closed frontier, Anthropic, OpenAI, Google DeepMind,
still beats all of the above on the hard stuff, but it's cloud/API only. That gap is the whole reason
for the hybrid: local for the bulk, cloud for the gnarly.

---

## Daily flow (vs your `claude --resume`)

```bash
# Ollama's already running (login service). Then:
cd ~/git/subsonic
aider                 # -> prompt. chat, it edits + auto-commits. this IS your --resume moment

# hard night / giant-log debugging / long marathon:
claude --resume       # keep cloud for the stuff local chokes on
```
Two terminal commands, pick by job. Same *shape* as now.

---

## What's different / honest hoops
1. **Reasoning drops a notch** — multi-file "diagnose from the log" needs more hand-holding.
2. **Smaller context** — 32K–128K, and long context eats RAM. Be surgical; giant logs = reach for cloud.
3. **You lose the MCP ecosystem** (Linear, Chrome renders, memory files, computer-use). Aider keeps git + files + shell. *If MCP matters, use **Cline** (VS Code) instead — it supports MCP + local models, but it's a GUI, not a CLI.*
4. **Edits fail a bit more** — weaker models botch diffs; aider retries, more churn than cloud.
5. **The machine works** — a 32B pegs the GPU + warms the Max while you dev on it.

**Stays good:** terminal-native, git-native (auto-commits), private/offline, no meter, no rate limits.

---

## TL;DR
`aider` (on `qwen2.5-coder:32b`) for the bulk. `claude --resume` for the hard. Both from the terminal.
