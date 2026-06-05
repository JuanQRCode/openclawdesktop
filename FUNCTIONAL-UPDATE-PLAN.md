# OpenClaw Desktop — Functional Update Plan (v2026.2.25 Alignment)

**Date**: 2026-06-05
**Current Desktop Version**: 1.1.0
**Target Agent Version**: 2026.2.25
**Upstream Status**: MrFadiAi/openclaw-one-click-installer last updated March 7 (v0.0.19). Our fork already includes all upstream. No new changes to pull.

---

## Background

The desktop app was forked from MrFadiAi/openclaw-one-click-installer (v0.0.19) and rebranded. The underlying OpenClaw agent has since evolved to v2026.2.25 with major security, feature, and model changes. This plan covers the functional gaps between the desktop app and the current agent.

The branding/docs/build fixes (P0-P1-P4 from the previous plan) are already complete. This plan covers functional alignment only.

---

## P0 — Critical: Data Integrity & Security

### 0.1 Gateway spawn must respect user-configured port
- **Problem**: `shell.rs` hardcodes `--port 18789` on both Windows and Unix paths. If user changes port in Settings via `save_gateway_config`, the new port is saved to `openclaw.json` but ignored at startup.
- **Impact**: Settings UI lies — changing port does nothing.
- **Fix**: Read `gateway.port` from config before spawning. Pass `--port {configured_port}` instead of hardcoded `18789`.
- **Files**: `src-tauri/src/utils/shell.rs` (lines 564-570)
- **Risk**: Low — straightforward config read before spawn.

### 0.2 Fix `allowInsecureAuth` override
- **Problem**: Desktop forces `gateway.controlUi.allowInsecureAuth = true` on every startup (`shell.rs` line ~486). Agent v2026.2.25 added stricter WebSocket auth with device pairing requirements. Desktop silently disables these protections.
- **Impact**: Any local network user can access the gateway without pairing. Defeats 2026.2.25 security model.
- **Fix**: Remove the forced override. Let the agent's auth defaults take effect. Add device pairing flow to Settings UI (or at minimum, stop forcing insecure mode).
- **Files**: `src-tauri/src/utils/shell.rs`
- **Risk**: Medium — removing this may break the desktop's own connection to the gateway. Need to implement token-based auth or local pairing first.

### 0.3 Update model IDs to match agent catalog
- **Problem**: `get_official_providers()` in `config.rs` has stale model IDs that don't match the agent's canonical catalog.
- **Drift**:

| Provider | Desktop ID | Agent canonical ID |
|----------|-----------|-------------------|
| Anthropic | `claude-opus-4-6-20260205` | `claude-opus-4-6` |
| Anthropic | `claude-sonnet-4-6-20260205` | `claude-sonnet-4-6` |
| OpenAI | `gpt-5.4`, `gpt-5.4-pro` | `gpt-5.2`, `gpt-5-mini` |
| Google | `gemini-3.1-pro`, `gemini-3.1-flash-lite` | `gemini-3-pro-preview`, `gemini-3-flash-preview` |
| MiniMax | `minimax-m2.5` | `MiniMax-M2.5` (casing matters) |
| Moonshot | base URL `api.moonshot.cn/v1` | `api.moonshot.ai/v1` |

- **Impact**: Users get model-not-found errors or route to wrong models.
- **Fix**: Update all IDs in `get_official_providers()` to match agent's `defaults.ts` and `onboard-auth.models.ts`.
- **Files**: `src-tauri/src/commands/config.rs` (around line 291+)
- **Risk**: Low — string replacements in hardcoded catalog.

### 0.4 Bump security version threshold
- **Problem**: `check_secure_version()` requires `>= 2026.1.29`. Agent v2026.2.25 includes critical security fixes (gateway WS auth, exec approval hardening, workspace FS/sandbox protections).
- **Impact**: Desktop allows known-vulnerable agent versions without warning.
- **Fix**: Bump threshold to `>= 2026.2.25`.
- **Files**: `src-tauri/src/commands/config.rs` or wherever `check_secure_version` lives.
- **Risk**: Low.

---

## P1 — Important: Feature Parity

### 1.1 Gateway bind mode + password auth settings
- **Problem**: Agent supports `loopback`/`lan`/`tailnet`/`custom` bind modes and password auth. Desktop only supports token auth and always binds to default.
- **Impact**: Users who need LAN access or password protection can't configure it from the UI.
- **Fix**: Add bind mode dropdown and optional password field to Gateway Settings section.
- **Files**: `src/components/Settings/index.tsx`, `src-tauri/src/commands/config.rs` (save/load gateway bind + auth config)
- **Effort**: Medium.

### 1.2 Port 3000 frontend defaults (DONE)
- Already fixed in the branding phase: Settings state defaults and input fallback changed from 3000 to 18789.

### 1.3 Add missing provider presets
- **Problem**: Desktop has 11 provider presets. Agent supports 20+ including: Kilocode, BytePlus, Doubao, Xiaomi, NVIDIA, HuggingFace, Amazon Bedrock, GitHub Copilot, Vercel AI Gateway, Qianfan, Kimi Coding.
- **Impact**: Users of these providers must manually configure everything instead of using a preset.
- **Fix**: Add provider presets for the most popular missing ones. Consider reading from `openclaw models list` dynamically.
- **Files**: `src-tauri/src/commands/config.rs` (`get_official_providers`)
- **Effort**: Medium — each preset is ~15 lines of Rust.

### 1.4 Add tool API key configuration
- **Problem**: Settings only has Brave Search API key. Agent supports Perplexity, Firecrawl, ElevenLabs, Deepgram, and more.
- **Impact**: Users can't configure tool API keys from the UI.
- **Fix**: Add a "Tool API Keys" section in Settings with fields for major tool services.
- **Files**: `src/components/Settings/index.tsx`, env file read/write commands
- **Effort**: Medium.

### 1.5 Bridge/browser port handling
- **Problem**: Agent uses port 18790 (bridge for browser extension relay) and 18791 (browser control). Desktop doesn't expose or map these.
- **Impact**: Browser extension functionality broken when managed by desktop app.
- **Fix**: Document these ports. If desktop manages Docker, map them. Add to diagnostics.
- **Effort**: Low-medium.

---

## P2 — Important: Security Alignment

### 2.1 Exec approvals surface
- **Problem**: Agent v2026.2.25 added an exec approval workflow (`openclaw approvals`) for `system.run` commands. Desktop has no UI for this.
- **Impact**: Users can't approve/deny exec requests from the desktop app. Must use CLI.
- **Fix**: Add an "Approvals" page or section that shows pending approvals and allows approve/deny actions.
- **Files**: New component + Rust command wrapping `openclaw approvals` CLI
- **Effort**: High — new feature.

### 2.2 Device pairing UI
- **Problem**: Agent requires device pairing for operator sessions. Desktop skips pairing by forcing `allowInsecureAuth`. If we fix P0.2, we need a pairing flow.
- **Impact**: Blocks P0.2 fix.
- **Fix**: Add device pairing UI (show QR code or pairing token, confirm on agent side).
- **Files**: New component + Rust command wrapping `openclaw devices` CLI
- **Effort**: High — new feature, tightly coupled with P0.2.

### 2.3 Port killer safety
- **Problem**: `kill_all_port_processes()` in `service.rs` does `kill -9` on any PID found on port 18789 without verifying it's an OpenClaw process.
- **Impact**: Could kill unrelated processes that happen to use port 18789.
- **Fix**: Before killing, verify the process name contains "openclaw" or "node".
- **Files**: `src-tauri/src/commands/service.rs` (line ~412+)
- **Effort**: Low.

### 2.4 Security audit integration
- **Problem**: Agent has `openclaw security audit` with trust-model heuristics. Desktop only runs `openclaw doctor`.
- **Fix**: Add "Security Audit" button in Settings/Diagnostics that runs the security audit and shows results.
- **Effort**: Low-medium.

---

## P3 — Nice to Have: Extended Features

### 3.1 Additional channel plugins
- **Problem**: Desktop UI supports 8 channels. Agent supports 28+ via extensions (Signal, Matrix, Line, MS Teams, Twitch, Zalo, IRC, Nostr, Google Chat, BlueBubbles, Synology Chat, Nextcloud Talk, Voice Call, etc.)
- **Fix**: Use `openclaw plugins list` to dynamically discover available channel plugins. Add a "Plugin Marketplace" view.
- **Effort**: High.

### 3.2 Heartbeat `directPolicy` setting
- **Problem**: Agent v2026.2.25 changed heartbeat DM toggle to `directPolicy` (`allow`/`block`). Desktop backend has `every`/`target` only.
- **Fix**: Update heartbeat config to use new `directPolicy` field.
- **Effort**: Low.

### 3.3 Cron/Pipeline/Nodes CLI surfaces
- **Problem**: Agent has `openclaw cron`, `openclaw pipeline`, `openclaw nodes` subcommands with no desktop UI.
- **Fix**: Add basic UI wrappers or at minimum expose via a "CLI Terminal" panel.
- **Effort**: High per feature.

### 3.4 Dynamic model catalog sync
- **Problem**: Desktop hardcodes model presets. Agent can discover models via `openclaw models list/status`.
- **Fix**: Replace hardcoded presets with a dynamic fetch from the running agent.
- **Effort**: Medium.

---

## Execution Order

```
Phase 1 → v1.2.0 (ship-blocking fixes):
  P2.3 — Port killer safety (first — it's a live safety bug)
  P0.1 — Gateway spawn respects configured port (mechanical, easy to verify)
  P0.4 — Bump security version threshold to 2026.2.25
  P0.3 + P3.4 — Update model IDs NOW + add dynamic catalog fetch from agent
             (prevents recurring drift — Hickey: "the hardcoded approach is fragile")
  P0.2 — Decouple from P2.2: replace global allowInsecureAuth=true with
          local-loopback-only auth exception (unblocks security fix without
          requiring the full device pairing UI)

Phase 2 → v1.3.0 (security features):
  P2.2 — Device pairing UI (no longer blocks P0.2)
  P2.1 — Exec approvals UI
  P2.4 — Auto-run security audit on gateway start, surface warnings in dashboard

Phase 3 → v1.4.0 (feature parity — single Settings refactor):
  P1.1 + P1.4 — Combined Settings expansion: gateway bind/password + tool API keys
                 (extract reusable SettingsSection component, touch file once)
  P1.3 — Add missing provider presets (or replace with dynamic fetch from Phase 1)
  P1.5 — Bridge/browser port handling

Phase 4 → v2.0.0 (extended):
  P3.1 — Plugin marketplace for channel discovery
  P3.2 — Heartbeat directPolicy migration
  P3.3 — Cron/Pipeline/Nodes CLI surfaces
```

---

## Four Engineers Critique (2026-06-05)

**Composite score: 5.9/10** — Good problem identification, weak on testing and dependency management.

### Key Changes After Critique

1. **P0.2 decoupled from P2.2** — Carmack: "You can't block a critical security fix behind a high-effort feature." Use local-loopback auth exception instead of global allowInsecureAuth=true.
2. **P3.4 (dynamic catalog) elevated to Phase 1** — Hickey: "Hardcoded model IDs are inherently fragile. You'll be doing P0.3 again in 3 months." Merge with P0.3.
3. **P2.3 moved to first item** — Metz: "Port killer is a live safety bug. Fix it before anything else."
4. **P1.1 + P1.4 merged** — Metz: "Same file, same pattern. Extract SettingsSection component, add all fields once."
5. **Release version targets added** — Hickey: "Without shipping gates, phases are just a todo list."
6. **P2.4 changed from button to automated** — Cantrill: "Run security audit on every gateway start, not buried behind a click."
7. **Missing items flagged**: test strategy (unit + integration + manual per phase), config migration/downgrade story, hot-reload vs restart behavior for port changes, race condition in config read at spawn time.

---

## Validation Checklist

### Phase 1 (v1.2.0)
- [ ] Port killer only kills spawned PID tree, not arbitrary port occupants
- [ ] Gateway starts on user-configured port (test: change port in Settings, restart, verify)
- [ ] Security version check warns on < 2026.2.25
- [ ] Model IDs match agent's `defaults.ts` canonical aliases
- [ ] Dynamic model fetch falls back gracefully if agent unreachable
- [ ] `allowInsecureAuth` only applies to loopback connections, not LAN
- [ ] Unit test: config read → spawn args includes correct port
- [ ] Integration test: gateway starts, stops, restarts with non-default port

### Phase 2 (v1.3.0)
- [ ] Device pairing flow works end-to-end
- [ ] Exec approvals visible and actionable from desktop UI
- [ ] Security audit runs automatically on gateway start
- [ ] Dashboard shows security warnings if audit finds issues

### Phase 3 (v1.4.0)
- [ ] Gateway bind mode configurable (loopback/lan/tailnet/custom)
- [ ] Tool API keys configurable from Settings
- [ ] Missing providers available as presets
- [ ] Bridge port 18790 documented/mapped
- [ ] Config downgrade from v1.4.0 to v1.2.0 doesn't corrupt settings
