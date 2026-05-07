# OD Testing — Cross-Provider Verification Notes

> Companion to `KAMI-PORT.md`. Documents the four agent backends wired into
> this OD checkout, the patches that made them work, the verified test runs,
> and the cost / quality picture across providers as of May 2026.

---

## Four backends wired up

OD's bottom-left agent picker now shows four installed CLIs:

| Adapter | Bin | Source of truth | Status |
|---|---|---|---|
| **Claude Code** | `claude` (Anthropic 2.1.126) | Anthropic API via your subscription | ✓ verified end-to-end |
| **Claude Code · via Ollama (192.168.0.159)** | same `claude` binary, env override | Remote LAN Ollama server, Anthropic-shape `/v1/messages` | ✓ wired (limited by tool-capable models) |
| **Codex CLI** | `codex` (OpenAI 0.128.0) | OpenAI API via `~/.codex/auth.json` | ✓ verified end-to-end |
| **Gemini CLI** | `gemini` (Google 0.40.1) | Google API via `GEMINI_API_KEY` env | ✓ verified end-to-end |

---

## Patches applied

Three small surgical changes to upstream `nexu-io/open-design`:

### 1. `daemon/agents.js` — added `claude-ollama` adapter
A second entry under the `claude` adapter that re-uses the same binary but
spawns it with `ANTHROPIC_BASE_URL` pointed at the LAN Ollama server.
Default model list filtered to **tool-capable Ollama models only** (qwen3-coder,
qwen3, gpt-oss, devstral, deepseek-r1, mistral). Excludes phi4, gemma3,
codegemma, vision-only models — those return `400 "model does not support
tools"`.

### 2. `daemon/agents.js` — refreshed Gemini + Codex model lists for May 2026
- **Gemini** now leads with `gemini-3.1-flash-lite-preview` ($0.25/$1.50 per 1M)
  and includes `gemini-3.1-pro-preview`, `gemini-3-flash-preview`, etc.
- **Codex** leads with `gpt-5.3-codex` (verified working). Older `o3-mini-*`
  ids dropped per OpenAI's Jan 2026 deprecation. `o3-mini-high` listed but
  flagged because codex's default `web_search_preview` tool is incompatible.

### 3. `daemon/agents.js` — Gemini headless workaround
Added `env: { GEMINI_CLI_TRUST_WORKSPACE: 'true' }` to the gemini adapter so
the CLI doesn't refuse to run in OD's `.od/projects/<id>/` cwd.

### 4. `daemon/server.js` — env merge in spawn()
Changed `env: { ...process.env }` to `env: { ...process.env, ...(def.env || {}) }`
so adapter-declared env vars (the ANTHROPIC_BASE_URL override, the Gemini
trust flag) actually flow through to the spawned child.

---

## Pre-flight setup (for future sessions)

```bash
# 1. Bootstrap OD daemon with both API keys + Gemini trust flag in env
cd ~/Documents/code/open-design
set -a
source ~/.config/environment.d/sio-openai.conf   # OPENAI_API_KEY
source /home/gyasis/Documents/code/gemini-mcp/.env   # GEMINI_API_KEY
set +a
export GEMINI_CLI_TRUST_WORKSPACE=true
pnpm dev:all   # daemon :7456 + Vite :5174
```

The CLIs themselves are persisted globally — no install repeat needed:
- `claude` 2.1.126 at `/home/gyasis/.local/bin/claude`
- `gemini` 0.40.1 at `/home/gyasis/.nvm/versions/node/v22.22.2/bin/gemini`
- `codex` 0.128.0 at `/home/gyasis/.nvm/versions/node/v22.22.2/bin/codex`

`GEMINI_API_KEY` is also persisted in `~/.bashrc` so any new shell inherits it.

`OPENAI_API_KEY` lives in `~/.config/environment.d/sio-openai.conf` (loaded at
gnome-session start). Codex auth is stored in `~/.codex/auth.json`.

### Common gotchas
- **Gnome-terminal sessions opened before the OPENAI_API_KEY was fixed
  inherit the stale value.** Open a fresh terminal to verify, or re-source
  `sio-openai.conf` explicitly.
- **codex login is interactive** when re-keying. Re-auth with
  `printenv OPENAI_API_KEY | codex login --with-api-key`.
- **`gemini --yolo` alone is not enough.** Without `GEMINI_CLI_TRUST_WORKSPACE`
  it silently downgrades to "approval mode default" and exits.
- **Ollama-backed claude** only works with **tool-capable** models. The
  current `agents.js` model list reflects this — don't add phi4 / gemma3
  back in.

---

## Verified runs (gallery: `saved-runs/`)

| File | Provider × Model × DS | Size | Sections | Wall | Cost (est.) |
|---|---|---|---|---|---|
| `marcus-chen_kami.html` | Claude Opus 4.7 × kami | 14 KB | 7/7 (resume) | ~5 min | ~$0.70 |
| `maya-bhattacharya_linear.html` | Claude Opus 4.7 × linear-app | 16 KB | 7/7 (resume) | ~5 min | ~$0.70 |
| `tech-landing_vercel_gemini-flash-lite.html` (v1) | Gemini 3.1 Flash-Lite × Vercel | 2.7 KB | 3/6 (truncated, 1 turn) | ~45 sec | ~$0.03 |
| `tech-landing_vercel_gemini-flash-lite_iterated.html` (v3) | Gemini 3.1 Flash-Lite × Vercel × 5 turns | 3.9 KB | 6/6 (after iteration) | ~3 min total | ~$0.15 |
| `tech-landing_vercel_codex-gpt53.html` | OpenAI GPT-5.3 Codex × Vercel | 14.4 KB | **6/6 in one shot** | ~9 min | ~$0.20 |

### Provider strengths

- **Claude Opus 4.7** — best for typography-dense / multi-section documents
  (resumes, white papers). High completeness, slow, expensive.
- **Gemini 3.1 Flash-Lite** — best for **cheap iteration**. Truncates on
  first pass, but at $0.03/turn you can fan out or iterate freely.
- **GPT-5.3 Codex** — best **single-shot completeness** for tech artifacts.
  Emits semantic `data-od-id` attributes the others didn't. ~3.5× cheaper
  than Opus for similar deliverable size.
- **Ollama-backed Claude** — free, but model selection is the constraint.
  Keep this for non-tool-heavy work or for runs where prompt-stack quality
  isn't critical.

### Cross-provider behavior notes

- **OD's prompt-stack is provider-agnostic** — every backend emitted the
  turn-1 question form, the turn-2 direction picker (when no brand spec),
  then the artifact. Each provider tailors the question fields slightly:
  Claude/Gemini ask broader brand questions, Codex asks for "Primary
  surface" / "Primary CTA" specifics.
- **Codex CLI uses `gpt-5.3-codex` by default**. `o3-mini` rejects codex's
  default `web_search_preview` tool with HTTP 400 — only viable with
  `-c features.web_search=false`.
- **Token-cost UI numbers ($0.29, $0.31) are estimates** — actual billing
  depends on whether you're on a subscription (included) vs API key (charged).
  All Claude Code runs above are subscription-billed; Gemini and Codex runs
  hit the API and incur the listed cost.

---

## Tooling notes (Playwright MCP)

Two Playwright MCPs are configured in `~/.claude.json`:

- `playwright` — runs with `--extension` flag. Pairs with the user's real
  Chrome via the Playwright extension. **Fragile**: if the paired Chrome tab
  closes/refreshes, the bridge dies and recovery requires user-side
  re-pairing. Use only when you explicitly need to drive the user's logged-in
  Chrome session (e.g. LinkedIn cookies).
- `playwright-video-tools` — runs with `--browser chrome`, no extension flag.
  Spawns its own Chrome instance, fully independent. **Robust** — survives
  tab closures, no extension pairing needed. **Use this by default for
  routine UI driving.**

This preference is also saved to user memory at
`feedback_playwright_mode_preference.md`.

---

## Reproducing the gallery

```bash
cd ~/Documents/code/open-design
pnpm dev:all   # see "Pre-flight setup" above for env

# Open http://localhost:5174 (or whatever port Vite chose)
# Bottom-left agent picker → pick provider + model
# Sidebar → Prototype tab → name → DS → Create
# Paste prompt → answer turn-1 form → answer turn-2 direction picker
# Watch artifact land in iframe
# Share menu → Export as standalone HTML → save to ~/Documents/code/open-design/saved-runs/
```

Five canonical prompts to reproduce the gallery are stored as the briefs in
each saved-runs file's `<artifact>` payload (search the chat history of any
saved project under `.od/projects/<id>/conversations/`).
