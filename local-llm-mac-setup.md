# Local / hybrid LLM coding on Apple Silicon Macs

Goal: run most coding work through a **local** model on the Mac (free, private, offline),
and keep cloud Claude (`claude --resume`) only for the gnarly long-horizon stuff.

> ⚠️ Model + tool specifics move monthly; this is a snapshot. Two live sources of truth:
> **Aider's leaderboard** (ranks models on real code-edit accuracy) and
> **ollama.com/library** (current model tags/sizes). Verify before committing.

### Provisioning status
- **M4 Max (48GB), `kris-m4max`** — ✅ **provisioned 2026-07-11.** Daily driver: `qwen3-coder:30b`.
- **M4 Air (16GB), `kris-m4air`** — ⬜ not yet done. Follow this doc. Default: `qwen2.5-coder:7b`
  (qwen3-coder does **not** fit 16GB; see the per-machine section). This is also the Subsønic dev + play-test box.

> **If you are a Claude session setting up the M4 Air:** do the *Install* and *One-time config*
> sections verbatim, then in *Per machine* pull `qwen2.5-coder:7b` (not the 30B). The install gotchas
> (Python version, pipx) are identical on both machines. Read the ⚠️ boxes; they cost real time on the Max.

---

## The two pieces of software

1. **Ollama**: the engine. Runs the model, serves a local API. Background daemon; you forget it exists.
2. **Aider**: the CLI. Your `claude` analog: terminal, git-native, chats + edits + auto-commits.

### Install (brew)

```bash
# 1. Ollama (real brew formula) — install + run as a login service
brew install ollama
brew services start ollama            # starts now + on every login
```

```bash
# 2. Aider — via pipx (PyPI-fresh, isolated venv; stays current on a fast-moving tool)
brew install pipx
```

> ⚠️ **The Python-version gotcha (this is the one that bites).** Aider pins an old numpy and only
> supports Python **≤ 3.12**. If pipx's default Python is 3.13 or 3.14, `pipx install aider-chat`
> **fails**: pip can't satisfy modern aider on the too-new Python, backtracks all the way to an ancient
> aider release that pinned `numpy==1.24.3`, then tries to *compile* that numpy from source and dies with
> `BackendUnavailable: Cannot import 'setuptools.build_meta'`. It looks like a setuptools/numpy bug. It is
> not. It's a Python-too-new problem. On the M4 Max (2026-07-11) pipx defaulted to 3.14 and hit exactly this.
>
> pipx picks its default Python from whatever Python *pipx itself* runs on (brew installs it against the
> latest Python), so check it: `pipx environment | grep DEFAULT_PYTHON`. If it's 3.13+, install a 3.12 and
> point pipx at it explicitly.

```bash
# Install a supported Python and install aider against it explicitly:
brew install python@3.12
pipx install aider-chat --python /opt/homebrew/bin/python3.12
pipx ensurepath                        # puts ~/.local/bin (the `aider` command) on PATH; restart shell after

#   ⚠️ Use /opt/homebrew/bin/python3.12 — NOT /opt/homebrew/opt/python@3.12/libexec/bin/python3.12.
#      The libexec dir only has an unversioned `python3` symlink; pipx errors "No executable ... found".
#   upgrade aider anytime:  pipx upgrade aider-chat
```

```bash
# Cleaner alternative (fetches its own compatible Python; sidesteps the whole gotcha above):
brew install uv
uv tool install --python 3.12 aider-chat
#   This is what aider's own official installer does under the hood. Pick this if starting fresh and you
#   don't already have a 3.12; pick the pipx path above to match what the Max runs.
```

Verify: `aider --version` should print `aider 0.86.2` (or newer).

### One-time config

```bash
# Tell aider where Ollama lives (add to ~/.zshrc)
echo 'export OLLAMA_API_BASE=http://127.0.0.1:11434' >> ~/.zshrc && source ~/.zshrc
```

> Note: `~/.zshrc` is only sourced by **interactive** shells, so a non-interactive check
> (`zsh -c 'echo $OLLAMA_API_BASE'`) shows it unset; that's expected. Your real terminal has it.
> Aider/litellm also defaults to `localhost:11434` when the var is missing, so local pulls work either way;
> setting it just silences aider's "OLLAMA_API_BASE: Not set" warning and future-proofs a non-default host.

```bash
# Set a default model so you never retype it — ~/.aider.conf.yml
# M4 Max:
cat > ~/.aider.conf.yml <<'YML'
model: ollama/qwen3-coder:30b
YML

# M4 Air (16GB) — use the small model instead:
# cat > ~/.aider.conf.yml <<'YML'
# model: ollama/qwen2.5-coder:7b
# YML
```

---

## Model menu (pick by job)

Rough Claude-tier feel is a loose analogy, not a spec, and open coder-tuned models often
punch near much bigger general models on code specifically.

| Model (ollama tag) | ~Disk (Q4) | Ctx | Claude-tier feel | Best for |
|---|---|---|---|---|
| `qwen2.5-coder:7b` | ~4.7 GB | 32K | **Haiku-ish** | fast greps, renames, boilerplate. **The M4 Air default.** |
| `qwen2.5-coder:14b` | ~9 GB | 32K | Haiku+ | a notch smarter, still snappy |
| `phi4` (~14B) | ~9 GB | 16K | Haiku+ | small but punchy reasoner; good general small model |
| `deepseek-coder-v2:16b` (MoE) | ~9 GB | 128K | Haiku→Sonnet | efficient coder, only fires part of the net per token |
| `codestral:22b` | ~13 GB | 32K | Sonnet-ish | solid dedicated coder (Mistral). ⚠️ non-production license; verify before shipping |
| `qwen2.5-coder:32b` | ~20 GB | 32K | Sonnet-ish | last-gen daily driver; still excellent on pure code-repair (~73.7 aider) |
| **`qwen3-coder:30b`** ⭐ | **~19 GB** | **256K** | **Sonnet-ish** | **M4 Max daily driver.** MoE (30B total / ~3.3B active): fast *and* huge context. Current-gen, agentic-tuned. |
| `qwen3:32b` (general) | ~20 GB | 128K | Sonnet-ish | strong all-rounder when you want reasoning, not just code |
| `deepseek-r1:32b` (reasoning) | ~20 GB | 128K | Sonnet, "thinks" | chain-of-thought tuned; better on hard problems, but slower + babbles (you hate that) |
| `llama3.3:70b` | ~40 GB | 128K | **Opus-approaching** | best local general reasoning; **tight on 48GB, close other apps + keep context short** |

**qwen3-coder sizing reality:** on ollama it only exists as **30B (19GB)** and **480B (290GB)**.
There is *no* small (7B/8B) qwen3-coder. That's why the Air can't run it and stays on `qwen2.5-coder:7b`.

**qwen3-coder:30b vs qwen2.5-coder:32b (honest):** roughly a wash on raw code-edit accuracy;
qwen3-coder wins on context (256K vs 32K), speed (MoE, ~3.3B active vs 32B dense), and being current-gen.
Net call for the Max: qwen3-coder is the better *daily driver*. A/B them before trusting either blindly.

**Doesn't fit on 48GB (server/API only, listed so you know the ceiling):**
qwen3-coder:480b (~290GB), DeepSeek-V3 / full R1 (~671B MoE), Llama 405B. Big box or an API, not your Mac.

### Pull commands

```bash
# M4 Max:
ollama pull qwen3-coder:30b       # ⭐ daily driver
ollama pull qwen2.5-coder:7b      # optional fast little sidekick for trivial edits

# M4 Air (16GB):
ollama pull qwen2.5-coder:7b      # ⭐ the Air's daily driver; ~4.7GB, coexists with the game

# list / remove:  ollama list  /  ollama rm <tag>
```

---

## Per machine (two very different boxes)

| Machine | Default model | Notes |
|---|---|---|
| **M4 Max (48GB)** | `qwen3-coder:30b` | local carries the load; 70B possible with apps closed |
| **M4 Air (16GB)** | `qwen2.5-coder:7b` (~4.7GB) | fits with headroom, coexists with the game running |

**M4 Air rules (16GB is tight; it's also your Subsønic dev + play-test box):**
- **qwen3-coder won't fit** (19GB > 16GB). Don't pull it there. Stay on `qwen2.5-coder:7b`.
- `qwen2.5-coder:14b` (~9GB) is a stretch: only with the game + heavy apps closed and a short context.
- Set **`keep_alive` short** on the Air (`OLLAMA_KEEP_ALIVE=30s`, or `0` to unload after each reply) so
  the model frees RAM the moment you go stress-test the game. Watch memory pressure; the Air is prone to it.
- Honest tilt: on the Air the hybrid leans **toward cloud**. 16GB only hosts a small/weaker model and it's
  your game box, so let the 7B do quick/mechanical stuff and reach for `claude` for anything real.

---

## Model-maker ranking (my honest take, coding-weighted)

Opinion, not gospel. Task-dependent and shuffles monthly; a maker's *best current model* matters more than
the maker. You ship commercially, so check licenses too (flagged below).

1. **Alibaba / Qwen** — best open family for local coding right now. Broad size range, coder-tuned variants
   (Qwen3-Coder is the current gen), top quality-per-parameter, mostly Apache-2.0 (commercial-safe). Your
   daily driver lives here on both boxes.
2. **DeepSeek** — frontier-level open capability + strong coding/reasoning. Flagship (V3 / R1) is too big for
   48GB, but the smaller + distilled variants are excellent. Permissive (MIT-ish) licenses.
3. **Meta / Llama** — the ecosystem backbone: best-supported, most reliable, everything works with it; a notch
   behind the top two on raw quality. Read the Llama community license for commercial use.
4. **Mistral** — solid and efficient (Codestral for code), but slipped behind Qwen/DeepSeek on the open
   frontier. ⚠️ Codestral carries a non-production license clause; verify before you ship with it.
5. **Microsoft / Phi** — punches above its weight at *small* sizes (great fast tier), but makes no large
   models, so a low ceiling. Permissive (MIT).
6. **Google / Gemma** — fine, but generally a notch behind for local use; Google's real strength (Gemini) is
   closed, not something you run.

**Separate tier (does NOT run on your Mac):** the closed frontier (Anthropic, OpenAI, Google DeepMind) still
beats all of the above on the hard stuff, but it's cloud/API only. That gap is the whole reason for the
hybrid: local for the bulk, cloud for the gnarly.

---

## Daily flow (vs your `claude --resume`)

```bash
# Ollama's already running (login service). Then:
cd ~/git/subsonic
aider                 # -> prompt. chat, it edits + auto-commits. this IS your --resume moment

# hard night / giant-log debugging / long marathon:
claude --resume       # keep cloud for the stuff local chokes on
```

Two terminal commands, pick by job. Same *shape* as now. First `aider` after a reboot spends ~10s loading
the model into the GPU, then it's snappy.

---

## What's different / honest hoops

1. **Reasoning drops a notch** — multi-file "diagnose from the log" needs more hand-holding.
2. **Context**: qwen3-coder:30b gives you 256K (big, use it), but long context still eats RAM; on the Air's
   7B you're back to ~32K, so be surgical there. Giant logs on the Air = reach for cloud.
3. **You lose the MCP ecosystem** (Linear, Chrome renders, memory files, computer-use). Aider keeps git +
   files + shell. *If MCP matters, use **Cline** (VS Code) instead — supports MCP + local models, but it's a
   GUI, not a CLI.*
4. **Edits fail a bit more** — weaker models botch diffs; aider retries, more churn than cloud.
5. **The machine works** — a 30B pegs the GPU + warms the Max while you dev on it.

**Stays good:** terminal-native, git-native (auto-commits), private/offline, no meter, no rate limits.

---

## TL;DR

- **M4 Max:** `aider` (on `qwen3-coder:30b`) for the bulk. `claude --resume` for the hard.
- **M4 Air:** `aider` (on `qwen2.5-coder:7b`) for quick/mechanical only; lean on `claude` for anything real.
- Both from the terminal. Install gotcha to remember: **aider needs Python ≤ 3.12**; don't let pipx use 3.13/3.14.

---

## Changelog
- **2026-07-11** — M4 Max provisioned. Ollama 0.31.1 + aider 0.86.2 (on Python 3.12). Swapped daily driver
  from `qwen2.5-coder:32b` to `qwen3-coder:30b` (256K ctx, MoE speed) and deleted the old 32B to reclaim
  ~19GB. Documented the pipx/Python-3.14 install trap.
