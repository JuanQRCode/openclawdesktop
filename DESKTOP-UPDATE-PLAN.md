# OpenClaw Desktop — Comprehensive Update Plan

**Date**: 2026-06-05
**Current Version**: 1.1.0
**Target**: Full rebrand completion + OpenClaw v2026.2.25+ alignment + build fixes
**Status**: EXECUTED (2026-06-05)

---

## Context

The Tauri desktop app was partially rebranded from "OpenClaw Manager" to "OpenClaw Desktop" (commit `6c89305`). The underlying OpenClaw agent has been updated to v2026.2.25. This plan covers every area that needs attention — from build blockers to documentation cleanup.

---

## P0 — Build Blockers (Must fix before any release)

### 0.1 Missing icon assets
- **Problem**: `tauri.conf.json` references `icons/32x32.png`, `icons/128x128.png`, `icons/128x128@2x.png`, `icons/icon.icns`, `icons/icon.ico` — none exist in `src-tauri/icons/`
- **Impact**: `tauri build` will fail
- **Fix**: Generate all required icon sizes from current `public/claw.svg`

### 0.2 Missing logo.png
- **Problem**: Sidebar, App, Setup reference `public/logo.png` which doesn't exist (only `claw.svg` exists)
- **Impact**: Broken image in app UI
- **Fix**: Either generate `logo.png` from SVG or update refs to use `claw.svg`

### 0.3 Updater artifacts disabled
- **Problem**: `"createUpdaterArtifacts": false` in `tauri.conf.json` prevents signed update artifacts from being generated during CI builds
- **Impact**: Desktop auto-updater cannot work
- **Fix**: Set `"createUpdaterArtifacts": true` (or Tauri 2 equivalent), ensure `latest.json` on openclawdesktop.com is maintained

### 0.4 DevTools in production
- **Problem**: `"devtools": true` in `tauri.conf.json` ships Chrome DevTools in release builds
- **Impact**: Security surface; users can inspect internals
- **Fix**: Set `"devtools": false` for release builds

---

## P1 — Rebrand Completion (Manager → Desktop)

### 1.1 README.md — Full rewrite needed
- Title: "OpenClaw Manager" → "OpenClaw Desktop"
- Clone URL: `MrFadiAi/openclaw-one-click-installer` → `JuanQRCode/openclawdesktop`
- OpenClaw link: `miaoxworld/OpenClawInstaller` → `openclaw/openclaw`
- Project tree: `openclaw-manager/` → `openclaw-desktop/`
- Model list: GPT-4o, Claude 3.5 → match current hardcoded 2026-era models
- Node version: ≥18 → ≥22 (matches actual code requirement)
- Port: "3000" references → 18789

### 1.2 RELEASE.md
- Points to `MrFadiAi/openclaw-one-click-installer/releases` → `JuanQRCode/openclawdesktop/releases`

### 1.3 SETUP_GUIDE.md
- "OpenClaw Manager" → "OpenClaw Desktop" throughout
- Old clone URL → new
- "OpenClaw Manager.app" → "OpenClaw Desktop.app"
- References "Testing" page (unreachable) → remove or note as hidden

### 1.4 MULTI_AGENT_GUIDE.md
- "OpenClaw Manager" in step 2 → "OpenClaw Desktop"

### 1.5 Frontend UI strings
| File | Current | Fix |
|------|---------|-----|
| `App.tsx` | `managerUpdate*` variable names, "Manager v{version}" | Rename to `desktopUpdate*`, "Desktop v{version}" |
| `Settings/index.tsx` | "latest Manager version" comment | → "latest Desktop version" |
| `Header.tsx` | "View Manager application console logs" | → "View application logs" |

### 1.6 Backend naming
| File | Current | Fix |
|------|---------|-----|
| `platform.rs` | `get_manager_config_file_path()` → `manager.json` | Consider renaming function but keep `manager.json` filename for backward compatibility |

---

## P2 — OpenClaw v2026.2.25+ Alignment

### 2.1 Verify hardcoded model IDs
- `config.rs` has 11 providers with ~2 suggested models each
- Current models (from code): `claude-opus-4-6-20260205`, `gpt-5.4`, `gemini-3.1-pro`, `minimax-m2.5`, etc.
- **Action**: Cross-reference with `openclaw models` CLI output from v2026.2.25 and update any stale IDs
- Lower risk: users can add custom models manually

### 2.2 Security version threshold
- `check_secure_version` requires `>= "2026.1.29"`
- v2026.2.25 includes critical security fixes (gateway auth, workspace FS, exec approvals)
- **Action**: Review if threshold needs bumping

### 2.3 CLI help snapshots
- `help.txt` / `cli_help.txt` show v2026.3.2 help
- **Action**: Re-capture from target CLI version if publishing docs

### 2.4 Gateway port consistency
| Layer | Port | Fix |
|-------|------|-----|
| `service.rs` hardcoded | 18789 | Keep (correct default) |
| `shell.rs` spawn gateway | 18789 | Keep |
| Settings `get_gateway_config` default | **3000** (wrong) | Fix to 18789 |
| Header.tsx fallback | 18789 | Keep |

---

## P3 — Architecture Cleanup

### 3.1 Dead code removal
| Item | Action |
|------|--------|
| `components/Testing/index.tsx` | Remove (not in router, never reached) |
| `components/Service/index.tsx` | Remove (orphan, Dashboard duplicates) |
| `hooks/useService.ts` | Remove (unused) |
| `hooks/useServicePolling.ts` | Remove (unused) |
| `hooks/useEnvironment.ts` | Remove (unused) |
| `stores/appStore.ts` | Evaluate — remove if truly unused |

### 3.2 Service polling dedup
- Both `App.tsx` and `Dashboard` independently poll service status every 3s
- **Action**: Consolidate into a single polling mechanism

### 3.3 Legacy API shim
- `lib/tauri.ts` has legacy flat `api` object alongside modern `src/api/` modules
- **Action**: Migrate any remaining consumers to modern API, then remove shim

### 3.4 Backend commands without UI
- `get_heartbeat_config` / `save_heartbeat_config` — no frontend
- `get_personality_file` / `save_personality_file` — no frontend
- **Action**: Either add UI or document as CLI-only features

---

## P4 — Documentation Accuracy

### 4.1 Node version
- README/SETUP say ≥18; code requires ≥22
- **Fix**: All docs → ≥22

### 4.2 Gateway port
- README says "3000" in one place
- **Fix**: All references → 18789

### 4.3 Model list
- README lists GPT-4o, Claude 3.5 Sonnet, Gemini 3 (Pro/Flash)
- Actual hardcoded: `gpt-5.4`, `claude-opus-4-6-20260205`, `gemini-3.1-pro`, etc.
- **Fix**: Update README to match actual `get_official_providers()`

### 4.4 Release workflow notes
- Still references v0.0.19 hotfix and "Next-Gen 2026 AI Models"
- **Fix**: Update release template for v1.x line

---

## P5 — Security Hardening (Optional but recommended)

### 5.1 CSP null
- No Content Security Policy configured
- **Action**: Add restrictive CSP in `tauri.conf.json`

### 5.2 Telegram tokens in WebView
- Channels UI makes `fetch()` calls to `api.telegram.org` directly from frontend JS with bot token
- **Action**: Move to Rust command to keep tokens out of WebView context

### 5.3 Gateway token in URL
- `get_dashboard_url` appends auth token as query param (`?token=xxx`)
- **Action**: Consider using a session cookie or header-based auth instead

### 5.4 Port killer behavior
- `kill -9` on anything occupying port 18789 — could kill unrelated processes
- **Action**: Add PID verification before killing

---

## P6 — CI/CD Fixes

### 6.1 `build-windows.yml`
- Hardcoded `tagName: v1.0.0` — won't work for future versions
- No signing secrets configured
- **Fix**: Parameterize tag, add secrets

### 6.2 `release.yml`
- Release notes template outdated (v0.0.19 content)
- **Fix**: Update for v1.x series

### 6.3 `Cargo.lock` not committed
- Gitignored → builds aren't reproducible
- **Action**: Evaluate committing `Cargo.lock` for application crates (recommended by Cargo)

---

## Four Engineers Critique (2026-06-05)

**Composite score: 7.0/10** — Good coverage, needs prioritization and specificity fixes.

### Key Changes After Critique

1. **P2.4 (port default 3000→18789) elevated to P0** — Carmack/Hickey/Cantrill all flagged: if user saves Settings without changing port, it overwrites working 18789 with 3000. Data integrity bug.
2. **P1 + P4 merged** — Both touch the same markdown files. Do once, not twice.
3. **P3 (dead code) moved to separate follow-up PR** — Don't mix cleanup with ship-critical fixes. Metz: need clean revert target.
4. **P5.4 (port killer) elevated to P2** — Cantrill: `kill -9` on any PID occupying 18789 is dangerous. Add PID verification.
5. **Missing items added**: version bump strategy (1.0.1?), `Cargo.lock` commit, rollback tag, icon generation tool (`tauri icon`), `latest.json` deployment strategy.
6. **Validation checklist expanded**: migration testing, supervisor restart, config round-trip.

---

## Execution Order (Revised)

```
Pre-work: git tag pre-update-v1.0.0 (rollback point)

Phase 1: P0 (Build blockers + port default fix + version bump)
  - Generate icons via `tauri icon public/claw.svg`
  - Fix logo.png reference → claw.svg
  - Fix createUpdaterArtifacts → true
  - Fix devtools → false
  - Fix port default 3000 → 18789 in get_gateway_config
  - Decide version: 1.0.1 or 1.1.0; update 3 manifests
  - Commit Cargo.lock

Phase 2: P1+P4 (Rebrand + Docs — single pass)
  - All Manager → Desktop string replacements
  - All old repo URL replacements
  - All doc accuracy fixes (Node ≥22, port 18789, model list)
  - Release workflow template update

Phase 3: P2 (v2026.2.25 alignment + port killer safety)
  - Verify model IDs via: npx openclaw models 2>&1 | grep -E 'id|name'
  - Review security threshold
  - Add PID verification to port killer

Phase 4: P5+P6 (Security + CI) — optional, ship-ready polish

Phase 5 (Separate PR): P3 (Dead code cleanup)
```

---

## Validation Checklist (post-execution)

- [ ] `npm run tauri:build` succeeds on macOS
- [ ] No "Manager" string in UI (grep check)
- [ ] No `MrFadiAi` or `miaoxworld` references (grep check)
- [ ] Icons render correctly in app and OS taskbar
- [ ] Gateway starts/stops correctly
- [ ] Gateway auto-supervisor restarts after crash
- [ ] AI provider list shows current 2026 models
- [ ] Desktop auto-updater endpoint resolves (`latest.json`)
- [ ] Config import/export round-trips without data loss
- [ ] Settings save with default port → 18789 (not 3000)
- [ ] Upgrade from v1.0.0: existing config survives
- [ ] README clone URL → `JuanQRCode/openclawdesktop`
- [ ] All docs say Node ≥22
- [ ] All docs say port 18789
- [ ] Version bumped consistently across tauri.conf.json, Cargo.toml, package.json
