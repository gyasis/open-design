# PRD — Upstream Sync (Phase 1 → Phase 2)

> **Status:** draft, not started
> **Branch:** `upstream-sync-plan` (this doc) — implementation will live on
> per-phase sub-branches (`upstream-sync-phase1-openai-compat`,
> `upstream-sync-phase2-nextjs-catchup`).
> **Owner:** gyasis
> **Author:** drafted 2026-05-07

## TL;DR

Our `main` (commit `a3e42dc`) is **308 commits behind** `nexu-io/open-design`'s
current main. Upstream went through two structural changes — a Vite → Next.js
16 frontend migration (`#66`) and a `daemon/` → `apps/daemon/` directory move
(`#102`) — that make a single rebase impractical. We'll catch up in two phases:
**Phase 1** cherry-picks one high-value pre-restructure commit (OpenAI-compat
provider, `#80`); **Phase 2** does a full re-port of our kami + multi-provider
work onto modern upstream.

`main` remains the shareable, working snapshot throughout. All upstream-sync
work happens on dedicated branches so anyone with the fork URL can clone and
run today's verified setup without waiting on this work.

## Background — what's on main today

- `KAMI-PORT.md`, `TESTING.md` documentation
- `design-systems/kami/DESIGN.md` — kami port (147 lines)
- 7 new skills under `skills/{resume,one-pager,long-doc,letter,portfolio,equity-report,changelog}/`
- `daemon/agents.js` — `claude-ollama` adapter + May-2026 model lists for Codex / Gemini + Gemini CLI trust env
- `daemon/server.js` — env merge in `spawn()` so adapter env reaches children
- `saved-runs/` — 5-artifact gallery proving the wiring works end-to-end

`main` was force-pushed to `gyasis/open-design` on 2026-05-07 over an older
upstream-sync state. **Do not mutate `main` from this branch.**

## Background — what's on upstream

`origin/main` (`nexu-io/open-design`) is at HEAD `XXXXXXX` (run `git fetch
origin && git rev-parse --short origin/main` to refresh). 308 commits ahead of
us. Highlights touching files we own:

| Upstream commit | Touches our files | Risk |
|---|---|---|
| `#71` Hermes + Kimi runtime adapters | daemon/agents.js | adapter list conflict |
| `#75` Windows ENAMETOOLONG fix | daemon/server.js | spawn() near our env-merge patch |
| `#80` zh-TW + OpenAI-compatible provider | daemon/server.js | **ADDS** new endpoint, no overlap with our patch |
| `#66` Vite → Next.js 16 migration | src/, vite.config.ts, package.json | full frontend rewrite |
| `#102` daemon → apps/daemon directory move | daemon/* → apps/daemon/* | **path rename** — our patches are at the old path |
| `#117`, `#185` pi + Kiro adapters | daemon/agents.js | more adapters added to the same file |
| `#92` +57 DESIGN.md from awesome-design-skills | design-systems/* | possible kami DS conflict |

The other ~280 commits are i18n locales (de/fr/ja-JP/ko/pt-BR/ru/fa/es/zh-TW),
Mac/Windows packaged runtime, Vercel self-deploy, UI fixes, and bug fixes — all
independent of our changes.

## Phase 1 — OpenAI-compat provider (cherry-pick `#80`)

### Goal

Add OpenAI-compatible provider support to OD so any `/v1/chat/completions`
endpoint (Ollama, LiteLLM, vLLM, Groq, DeepSeek, MiMo, Together, custom
proxies) can be configured from the Settings dialog without writing a CLI
adapter.

### Why this is the right phase-1 pick

- Pre-dates the daemon → apps/daemon move (`#102`), so the cherry-pick lands at
  paths that match our current main.
- Adds a *new* `POST /api/proxy/stream` endpoint at line ~1181 of `server.js`
  — well below our env-merge patch at line ~1040. Different file regions ⇒
  no conflict expected.
- Pure additive — doesn't refactor anything we changed.
- Unlocks Ollama-OpenAI shape, which is **cleaner than our current
  `claude-ollama` env-injection trick** because it bypasses Anthropic's
  tool-calling format requirement (some Ollama models reject it). May
  eventually deprecate the `claude-ollama` adapter.
- Also unlocks Groq, DeepSeek, Together, MiMo etc. without further work.

### Scope

Cherry-pick `f4c85ca` (commit `#80`) onto a new branch
`upstream-sync-phase1-openai-compat`. The commit's file set:

| File | Action | Keep? |
|---|---|---|
| `daemon/server.js` | +140 lines (new `/api/proxy/stream` endpoint) | ✓ keep |
| `src/providers/openai-compatible.ts` | new file (+129) | ✓ keep |
| `src/state/config.ts` | +7 (KNOWN_PROVIDERS registry) | ✓ keep |
| `src/components/SettingsDialog.tsx` | +20 (UI) | ✓ keep |
| `src/components/AgentIcon.tsx` | +19 (icon) | ✓ keep |
| `src/providers/anthropic.ts` | +9 (shared shape refactor) | ✓ keep |
| `package.json` | +1 dep | ✓ keep |
| `src/i18n/locales/zh-TW.ts` | new file (+481) | ✗ drop unless we want the locale |
| `src/i18n/{index,types}.ts` | +5 to register zh-TW | ✗ drop along with above |

**Net we want: ~325 lines across 6 files (zh-TW skipped).**

### Implementation steps

1. `git checkout -b upstream-sync-phase1-openai-compat` off `upstream-sync-plan`
2. `git fetch origin`
3. `git cherry-pick f4c85ca` (commit `#80`)
4. If clean → drop the zh-TW additions:
   ```bash
   rm src/i18n/locales/zh-TW.ts
   git restore --source HEAD~1 -- src/i18n/types.ts src/i18n/index.tsx
   git add -u && git commit --amend --no-edit
   ```
5. If conflicts on `daemon/server.js` → likely just a context-line mismatch
   near our env-merge. Resolve by keeping both: our env-merge AND the new
   endpoint.
6. `pnpm install` for the +1 dep
7. Smoke-test:
   - `pnpm dev:all`
   - In OD UI → Settings → confirm OpenAI-compat provider appears as a
     selectable option
   - Configure with `baseUrl: http://192.168.0.159:11434/v1` (LAN Ollama),
     paste any string as API key (Ollama ignores it), pick a model, run a
     trivial generation
   - Verify the response streams back correctly
8. `git push fork upstream-sync-phase1-openai-compat`
9. Open self-PR on `gyasis/open-design` from this branch → main, review the
   diff, merge

### Acceptance criteria

- [ ] OD daemon exposes `POST /api/proxy/stream`
- [ ] Settings dialog shows "OpenAI-compatible" provider tab/option
- [ ] Configuring `192.168.0.159:11434/v1` + a model id streams a response
- [ ] Existing `claude` / `claude-ollama` / `codex` / `gemini` adapters still work
- [ ] No regression in any of the 5 saved-runs gallery artifacts (re-render
      one per agent to confirm)
- [ ] No new test failures (`pnpm test`, if upstream's test suite still runs
      against our pre-Next.js layout)

### Estimated effort

**15–30 min.** Cherry-pick clean → ~10 min including smoke test. With minor
conflict on server.js → ~30 min.

### Risks

- `package.json` adds a dep that may have transitive churn in `pnpm-lock.yaml`
  — unlikely to break but worth checking the lockfile diff.
- The SSRF guard in `#80` blocks `192.168.0.0/24` ranges. **This blocks our
  192.168.0.159 Ollama server.** We'll need to either:
  - Add an allowlist env var (e.g. `OPENAI_COMPAT_INTERNAL_OK=192.168.0.159`)
  - Or comment out the internal-IP check (less safe)
  - Or run our Ollama behind a Cloudflare tunnel / Tailscale magic-DNS hostname
    (the cleanest fix — also future-proofs against laptop-on-different-LAN)

## Phase 2 — Full upstream catch-up (port to Next.js 16 + apps/daemon/)

### Goal

Bring this fork forward to current upstream HEAD. Re-port kami DS + 7 skills +
multi-provider wiring + saved-runs onto the post-`#102` directory layout and
the post-`#66` Next.js 16 frontend.

### Strategy

Don't try to merge or rebase. Do a **fresh re-port**:

1. Branch `upstream-sync-phase2-nextjs-catchup` from current `origin/main`
   (not from our main).
2. Copy our kami additions into the new structure:
   - `design-systems/kami/DESIGN.md` → same path (additive, no conflict)
   - `skills/{7 dirs}/` → same paths (additive, no conflict)
   - `saved-runs/` → same path (additive)
   - `KAMI-PORT.md`, `TESTING.md` → same paths (additive)
3. Re-apply multi-provider patches at the new paths:
   - `daemon/agents.js` → `apps/daemon/agents.js`
   - `daemon/server.js` → `apps/daemon/server.js`
   - Inspect upstream's current adapter shape (Hermes / Kimi / pi / Kiro
     adapters added) and merge our `claude-ollama` adapter alongside,
     not on top.
4. Update `KAMI-PORT.md` and `TESTING.md` to reflect new paths and any
   workflow differences from the Next.js migration (Vite-only commands like
   `pnpm dev:all` may have changed; the README/QUICKSTART on upstream is the
   source of truth).
5. Re-run all 5 saved-runs prompts against the modern fork to verify nothing
   regressed. If any drift, update the gallery.

### Implementation steps

1. From a separate workspace (don't pollute current main):
   ```bash
   git worktree add ../open-design-modern origin/main
   cd ../open-design-modern
   git checkout -b upstream-sync-phase2-nextjs-catchup
   ```
2. Copy kami + skills + docs + saved-runs from this fork.
3. Manually port `daemon/agents.js` → `apps/daemon/agents.js` patches:
   - Add `claude-ollama` adapter
   - Refresh Gemini / Codex `fallbackModels` to May-2026 ids (these may
     already be there in upstream — check first)
   - Add `GEMINI_CLI_TRUST_WORKSPACE` env on the gemini adapter
4. Manually port `daemon/server.js` → `apps/daemon/server.js` env-merge in
   spawn(). **Note**: if Phase 1 (OpenAI-compat) has already shipped upstream,
   our `claude-ollama` adapter may be redundant — consider dropping it in
   favor of the OpenAI-compat path.
5. `pnpm install`, run `pnpm dev:all` (or whatever Next.js 16 startup is),
   smoke-test all 5 saved prompts.
6. Push as `upstream-sync-phase2-nextjs-catchup`.
7. Decision point: do we **replace `main`** with this branch (force-push and
   accept the diff), or **merge** it into main (preserves git history)? Either
   works — force-push is cleaner for a personal fork.

### Acceptance criteria

- [ ] Fork tracks current upstream HEAD with kami port + multi-provider
      additions on top
- [ ] Next.js 16 frontend runs cleanly
- [ ] All 7 kami skills appear in the OD picker
- [ ] kami DS appears in the design-systems catalog
- [ ] All 4 agent backends (Claude / Codex / Gemini / OpenAI-compat) work
      end-to-end
- [ ] saved-runs gallery still reproducible (or re-rendered with current
      upstream prompt-stack changes)
- [ ] `KAMI-PORT.md` and `TESTING.md` updated to reflect any workflow
      changes from Next.js migration
- [ ] No regression in resume-tailor / daily-apply pipelines (they depend on
      the standalone `~/.claude/skills/kami/` which is untouched)

### Estimated effort

**3–5 hours**, broken roughly:

- 30 min: branch setup + copy additive files
- 60 min: port `agents.js` patches (merging with Hermes/Kimi/pi/Kiro adapters)
- 30 min: port `server.js` env-merge
- 60 min: smoke-test 5 prompts × 4 providers, compare against gallery
- 60 min: update KAMI-PORT + TESTING docs
- 30 min: cleanup + push + self-PR

### Risks

- Upstream may have **already added an Ollama-style adapter** as part of
  Hermes / Kimi / pi / Kiro PRs. Need to inspect before adding our
  `claude-ollama` to avoid duplication.
- The Next.js 16 migration may have changed how the SettingsDialog / agent
  picker / iframe-preview work. Some of the muscle memory in `KAMI-PORT.md`
  and `TESTING.md` may not apply.
- Upstream may have changed the prompt-stack itself (turn-1 form questions,
  direction picker). Our example prompts in saved-runs were captured against
  the old prompt-stack — outputs may differ on regen.

## Phase 3 (optional) — Upstream PR

### Goal

Propose kami DS + 7 skills + multi-provider improvements upstream so they
land in `nexu-io/open-design` proper.

### Why optional

- The kami DS is opinionated (parchment / serif / no italic) and may not fit
  upstream's "Neutral Modern as default" stance.
- The 7 skills are document-template scope; upstream already has 19 skills and
  a clear taste profile.
- Phase 2 will already be informed by upstream's current code, so the diff
  for a PR will be cleaner than today's snapshot.

### What to consider proposing

- The DESIGN.md for kami (already a strong DS, would extend the catalog)
- The 7 new skills (each is a folder, easy to merge)
- The `claude-ollama` adapter pattern (if not made redundant by OpenAI-compat)
- The KAMI-PORT.md provenance doc (gives credit to upstream conventions)

### Estimated effort

**2–4 hours**, mostly back-and-forth on review feedback. Don't start this
until Phase 2 is shipped and stable.

## Branch hygiene

| Branch | Purpose | Lifetime |
|---|---|---|
| `main` | Working shareable snapshot. **Do not mutate from this work.** | persistent |
| `upstream-sync-plan` (this branch) | PRD + planning. **Do not implement here.** | persistent (or delete after Phase 2 ships) |
| `upstream-sync-phase1-openai-compat` | Phase 1 implementation | merge into main when done |
| `upstream-sync-phase2-nextjs-catchup` | Phase 2 implementation | merge into main (or replace main) when done |

## Open questions / decisions needed before starting

1. **Phase 1 SSRF guard for LAN Ollama**: Tailscale, env-var allowlist, or
   inline patch? Pick before cherry-picking `#80`.
2. **Phase 1 with or without zh-TW locale**: skip by default. Reverse if user
   wants Traditional Chinese UI.
3. **Phase 2 timing**: ship Phase 1 standalone first, observe usage for a few
   days, then start Phase 2? Or do them back-to-back? (Default
   recommendation: ship Phase 1, wait, then Phase 2.)
4. **Phase 2 conflict resolution policy**: when our patch overlaps with an
   upstream feature (e.g. `claude-ollama` vs `#80` OpenAI-compat), keep ours,
   keep theirs, or keep both? Default recommendation: keep theirs unless ours
   adds something theirs doesn't.

## Out of scope

- Hermes / Kimi / pi / Kiro adapters from upstream — pulled in via Phase 2,
  not standalone work
- The Vite → Next.js migration — happens passively as part of Phase 2 (we
  start from current upstream)
- Mac / Windows packaging — let upstream own this; our fork is dev-only
- Vercel self-deploy — possibly useful for sharing, but separate decision
