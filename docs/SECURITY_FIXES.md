# Evolution API — Security Hardening (Klaus Fork)

This document describes the **security fixes** applied in this fork of `EvolutionAPI/evolution-api`.

> Goal: remove insecure defaults and close high-risk exposures with minimal behavior changes.

## Summary (what changed)

### ✅ Fixed: Public exposure of runtime storage (`/store`)
**Before**
- The app served the local `store/` directory as static files via HTTP (`/store`).
- This directory is used for runtime auth/session material (e.g., WhatsApp sessions).

**Risk**
- Remote attacker could download sensitive files → instance/session takeover.

**After**
- Static serving of `/store` is removed/commented out.
- If you need to expose artifacts, implement a dedicated admin route with strict authentication and allowlisting.

---

### ✅ Fixed: Default API key fallback
**Before**
- If `AUTHENTICATION_API_KEY` was not set, the service would fall back to a known default.

**Risk**
- Trivial compromise when operators forget to set the env var.

**After**
- No fallback key.
- Startup now **fails fast** unless `AUTHENTICATION_API_KEY` is present and reasonably strong.

---

### ✅ Fixed: Metrics IP allowlist logic bug
**Before**
- The allowlist check compared an array to `0` (always false), so it never blocked.

**Risk**
- Metrics endpoint could be exposed unintentionally.

**After**
- Correct `.length === 0` check.
- `X-Forwarded-For` is parsed into individual IPs.

---

### ✅ Hardened: Docker image defaults
**Before**
- Docker build copied `.env.example` into the image as `.env`.

**Risk**
- Insecure defaults could ship into production.

**After**
- Dockerfile no longer bakes an `.env` into the image.
- Operators must provide env vars at runtime.

## Operator notes (deployment)

- Set `AUTHENTICATION_API_KEY` to a strong random value (recommended 32+ chars).
- Ensure `/metrics` is protected (network policy + basic auth) if exposed at all.
- Prefer placing any runtime secrets outside of web-served paths.

## Before vs After quick checklist

- [ ] `/store` is not publicly accessible over HTTP
- [ ] `AUTHENTICATION_API_KEY` is set (strong random)
- [ ] metrics allowlist works as expected (if used)
- [ ] Docker image does not contain a baked `.env`
