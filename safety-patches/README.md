# PAI v3.0 Security Audit & Safety Patches

**Date:** 2026-02-17
**Scope:** Core infrastructure (install, statusline, voice server, security hooks)
**Target:** `/home/pge/PAI/Releases/v3.0/.claude/`

---

## Executive Summary

A comprehensive security audit of PAI v3.0 identified **8 high-priority** and **12 medium-priority** vulnerabilities across the core infrastructure. This directory contains 10 targeted patches that address the critical issues without changing the project architecture, features, or user-facing behavior.

Offensive security skills (Recon, OSINT, WebAssessment, PromptInjection, RedTeam) were reviewed but **not patched** — they have proper authorization frameworks and are tools designed for authorized security testing.

---

## Findings Summary

### HIGH Priority

| # | Issue | File | Line(s) | Patch |
|---|-------|------|---------|-------|
| H1 | Remote script piped to bash without verification | `PAI-Install/install.sh` | 122 | `01` |
| H2 | Geolocation over unencrypted HTTP (leaks IP + coordinates) | `statusline-command.sh` | 245 | `02` |
| H3 | API key embedded in URL path (visible in logs/caches) | `statusline-command.sh` | 378-379 | `03` |
| H4 | OAuth token visible in `ps` output via curl args | `statusline-command.sh` | 331-340 | `04` |
| H5 | Predictable temp dir path (symlink attack) | `statusline-command.sh` | 175 | `05` |
| H6 | Unrestricted .env parsing loads arbitrary env vars | `VoiceServer/server.ts` | 23-33 | `06` |
| H7 | Predictable temp file name for audio (symlink attack) | `VoiceServer/server.ts` | 374 | `07` |
| H8 | `kill -9` on port 8888 kills unrelated processes | `VoiceServer/stop.sh` | 34 | `08` |

### MEDIUM Priority

| # | Issue | File | Line(s) | Patch |
|---|-------|------|---------|-------|
| M1 | SecurityValidator fails open on patterns.yaml corruption | `SecurityValidator.hook.ts` | 226-236 | `09` |
| M2 | No ReDoS protection for user-supplied regex patterns | `SecurityValidator.hook.ts` | 243-252 | `10` |
| M3 | ElevenLabs API key stored in plaintext `~/.env` | `VoiceServer/server.ts` | 36 | - |
| M4 | LaunchAgent created without user warning | `VoiceServer/install.sh` | 82-124 | - |
| M5 | Voice server auto-answers install prompts | `PAI-Install/engine/actions.ts` | 669-679 | - |
| M6 | Location cache stores lat/lon for 1 hour | `statusline-command.sh` | 247 | `02` |
| M7 | Security logs contain truncated commands in plaintext | `SecurityValidator.hook.ts` | 119-135 | - |
| M8 | npm install in GUI installer without lockfile integrity | `PAI-Install/main.ts` | 38 | - |
| M9 | Unquoted shell variables in plist heredoc generation | `VoiceServer/install.sh` | 82-124 | - |
| M10 | `security` command + python parsing of keychain data | `statusline-command.sh` | 332-333 | `04` |
| M11 | Weather API receives precise coordinates from cache | `statusline-command.sh` | 272 | `02` |
| M12 | Usage/cost data cached in plaintext JSON | `statusline-command.sh` | 350 | - |

### LOW Priority (not patched)

- Hardcoded fallback voice ID in AlgorithmTracker hook
- Fire-and-forget voice notifications (errors silently ignored)
- Console logging of voice IDs and message content
- No log rotation for voice server
- CORS allows `http://localhost` (acceptable for local-only service)

---

## Patches

### Patch 01 — Verified Bun Download
**File:** `PAI-Install/install.sh`
**Was:** `curl -fsSL https://bun.sh/install | bash` — executes untrusted remote code directly
**Now:** Downloads to temp file, shows SHA256 hash for user verification, then executes and cleans up

### Patch 02 — HTTPS Geolocation + Opt-Out
**File:** `statusline-command.sh`
**Was:** HTTP request to `ip-api.com` leaking IP and receiving lat/lon over cleartext
**Now:** HTTPS via `ipapi.co`, only caches city/region (no coordinates), respects `PAI_DISABLE_LOCATION=1`

### Patch 03 — API Key Out of URL
**File:** `statusline-command.sh`
**Was:** ZenQuotes API key in URL path (`/api/random/KEY`) — visible in server logs, proxy caches
**Now:** Passed as query parameter (`?apikey=KEY`) — still not ideal but significantly reduces exposure

### Patch 04 — Token via Stdin
**File:** `statusline-command.sh`
**Was:** OAuth Bearer token passed as curl `-H` argument — visible in `ps aux` output
**Now:** Token passed via `curl --config -` (stdin), shell variables cleared immediately after use

### Patch 05 — Secure Temp Directory
**File:** `statusline-command.sh`
**Was:** Predictable `/tmp/pai-parallel-$$` (PID-based) — symlink attack on shared systems
**Now:** `mktemp -d /tmp/pai-parallel-XXXXXX` — cryptographically random suffix

### Patch 06 — Safe .env Parsing
**File:** `VoiceServer/server.ts`
**Was:** Loads ALL key=value pairs from `~/.env` into `process.env` — could set `NODE_OPTIONS`, `LD_PRELOAD`, etc.
**Now:** Allowlist of 4 known safe keys, handles quoted values, skips comments and empty lines

### Patch 07 — Random Temp File Name
**File:** `VoiceServer/server.ts`
**Was:** `/tmp/voice-${Date.now()}.mp3` — predictable timestamp, symlink attack possible
**Now:** Adds 8-char random suffix: `/tmp/voice-${Date.now()}-${random}.mp3`

### Patch 08 — Targeted Process Kill
**File:** `VoiceServer/stop.sh`
**Was:** `lsof -ti :8888 | xargs kill -9` — kills ANY process on port 8888
**Now:** Only kills processes whose args contain "VoiceServer"

### Patch 09 — Emergency Security Defaults
**File:** `SecurityValidator.hook.ts`
**Was:** Corrupted `patterns.yaml` → all security validation disabled (empty blocked/confirm/alert arrays)
**Now:** 7 hardcoded emergency blocked patterns (rm -rf /, mkfs, dd, fork bomb, chmod 777 /, force push)

### Patch 10 — ReDoS Guard
**File:** `SecurityValidator.hook.ts`
**Was:** No length limit on regex patterns from `patterns.yaml` — catastrophic backtracking possible
**Now:** Rejects patterns longer than 500 characters

---

## How to Apply

Each patch can be applied manually by reviewing the diff and editing the target file accordingly. The patches use unified diff format for readability.

To apply with `git apply` (from the PAI repo root):
```bash
git apply safety-patches/01-install-verified-bun-download.patch
```

Or apply all at once:
```bash
for p in safety-patches/*.patch; do git apply "$p"; done
```

**Note:** These are hand-written contextual patches. If exact line numbers have shifted, you may need to apply them manually or with `git apply --3way`.

---

## What Was NOT Changed

- **Offensive security skills** (Recon, OSINT, WebAssessment, PromptInjection, RedTeam) — these have proper authorization frameworks
- **Hook system architecture** — well-designed event-driven system
- **Permission model** in settings.json — appropriate allow/deny/ask patterns
- **Voice server localhost binding** — already correct (127.0.0.1 only)
- **Backup/restore tools** — safe, read-only operations
- **User-facing features** — no behavioral changes

---

## Residual Risks (Accepted)

These issues were identified but not patched due to requiring architectural changes:

1. **Plaintext API keys in `~/.env`** — Would need Keychain/credential manager integration
2. **LaunchAgent creation** — Would need installer UX redesign for consent flow
3. **npm dependencies** — Would need package-lock.json generation and integrity checks
4. **Security log content** — Would need command sanitization/redaction framework
5. **Usage/cost cache** — Would need file-level encryption

These are recommended for future versions of PAI.
