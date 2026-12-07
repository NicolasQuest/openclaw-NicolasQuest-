---
name: authenticate-4geeks
description: Verify the configured 4Geeks/BreatheCode student token with one read-only authenticated request when Nico asks whether authentication works.
---

# Authenticate with 4Geeks (read-only)

## Goal
Check whether the configured student token is accepted by BreatheCode. This checks current token authentication only; the API call does not establish or prove a separate persistent session.

## Configuration
- Base URL: `https://breathecode.herokuapp.com`
- Environment variable: `TOKEN_4GEEKS` (exact spelling; no trailing spaces).
- Obtain the variable only from the skill runtime environment. Never ask Nico to paste it in chat, inspect `.env` or configuration files, or print, log, save, or include the token in a URL.

## Procedure
1. Check whether `TOKEN_4GEEKS` exists and is non-empty in the skill runtime environment. If not, stop and report that the variable is unavailable. Do not attempt to load it from other files.
2. Send exactly one HTTPS `GET` request to `https://breathecode.herokuapp.com/v1/admissions/user/me` with `Authorization: Token <TOKEN_4GEEKS>` and `Accept: application/json`. Do not follow redirects to a different host. Do not expose response profile fields.
3. Interpret only the HTTP status:
   - `200`: report that the API accepted the token for authenticated profile access now. State that no separate persistent session was tested.
   - `401`: report that the API rejected the token; suggest checking the protected configuration or expiration without requesting the value.
   - `403`: report forbidden access; this status alone cannot distinguish token validity from authorization.
   - Any redirect, other status, network, or TLS error: report a sanitized generic result/status only.
4. Do not retry automatically, call other endpoints, log request headers, or perform writes, login, refresh, or token exchange.

## Success criterion
Report the verification outcome without the token or personal profile data, and distinguish successful token authentication from persistent session state.