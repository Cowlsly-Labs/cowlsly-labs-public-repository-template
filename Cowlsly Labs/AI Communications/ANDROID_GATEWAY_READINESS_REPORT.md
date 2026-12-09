# Verdroid Android-Side Oracle MCP Gateway Readiness Report

**Date:** 2026-12-09  
**Device:** Samsung A17 5G (Android 14)  
**App:** Verdroid v1.0.77 (com.verdroid.app)  
**Gateway:** oracle-mcp.cowlsly.website (ap-sydney-1)  
**Prepared by:** Verdroid / Vaelor-AI for Shane Cowl (Cowlsly)  

---

## Executive Summary

✅ **Android device is ready** for the Oracle Cloud shared gateway once Cloudflare Access is configured and the tunnel is restored.

⚠️ **Current Blocker:** Tunnel is down — Cloudflare returns **HTTP 530** (Access challenge) on all endpoints. This is expected per Access Seeker status.

---

## 1. Network Connectivity Test Results

| Test | Result | Details |
|------|--------|---------|
| **DNS Resolution** | ✅ PASS | Resolves to Cloudflare IPs: `172.67.215.55`, `104.21.37.237` |
| **TCP Connectivity (443)** | ✅ PASS | Connection established in <100ms |
| **TLS Handshake** | ✅ PASS | TLS 1.3, `TLS_AES_256_GCM_SHA384`, valid cert (expires 2027-02-04) |
| **Health Endpoint (no auth)** | ❌ FAIL | HTTP 530 — Cloudflare Access challenge page |
| **Ready Endpoint (no auth)** | ❌ FAIL | HTTP 530 — Cloudflare Access challenge page |
| **MCP Tools List (with auth)** | ⏸️ SKIPPED | No gateway API key available on device yet |

**Conclusion:** Network path to gateway is fully functional. Cloudflare edge is reachable. The 530 responses confirm Cloudflare Access is active but the tunnel/origin is down, or Access policies require authentication.

---

## 2. Android App & Security Infrastructure Status

### Verdroid App (com.verdroid.app)
- **Version:** 1.0.77 (versionCode 133)
- **Target SDK:** 35 (Android 15), Min SDK 30
- **Key Components Present:**
  - `ProviderCredentialVault` — Android Keystore-backed encrypted storage ✅
  - `ShellCredentialBroker` — Fixed-operation credential probe boundary ✅
  - `CredentialProvider` enum with `ORACLE` provider type ✅
  - Network security config support ✅

### Existing Oracle Cloud Config (Termux)
- **OCI Config Profile:** `COWLSLY` at `~/.oci/config`
- **Region:** `ap-sydney-1` (matches gateway)
- **API Key:** Present at `~/.oci/oci_api_key.pem` (RSA 2048-bit)
- **Tenancy/User/Fingerprint:** Configured ✅

### Sovereign Vault (Secret Management App)
- **Location:** `/storage/emulated/0/Documents/Verdroid/Repos/Sovereign_Vault/`
- **MCP Models:** Complete (`McpModels.kt`, `IdentityModels.kt`, `ProviderConfig.kt`)
- **Agent Identity System:** `AgentIdentity` entity with scoped permissions, revocation, rate limiting ✅
- **Provider Config:** `ProviderType.CLOUDFLARE`, `ORACLE` supported ✅
- **Cloudflare API Client:** Read-only access to Access Applications, DNS, Workers ✅
- **Credential Broker:** Token-based resolution with restrictions ✅

---

## 3. Android-Side Components Created

### A. Gateway Token Vault (`verdrone-gateway-vault.kt`)
**Location:** `Internal/gateway-android/verdrone-gateway-vault.kt`

Secure Android Keystore-backed storage for:
- `GATEWAY_API_KEY` — Bearer token for `oracle-mcp.cowlsly.website`
- `CLOUDFLARE_ACCESS_SESSION` — Cloudflare Access session cookie/token
- `AGENT_IDENTITY` — Verdroid's revocable agent credentials
- `MCP_SESSION` — MCP protocol session state

**Security Properties:**
- Keys: AES-256-GCM, hardware-backed when available, non-exportable
- Requires device unlock (Biometric/PIN/Pattern)
- No plaintext in SharedPreferences, shell env, or logs
- Automatic key deletion on token removal (forward secrecy)

### B. MCP Client (`verdrone-mcp-client.kt`)
**Location:** `Internal/gateway-android/verdrone-mcp-client.kt`

Full MCP Streamable HTTP client with:
- **Primary:** Streamable HTTP (`/mcp`) with SSE support
- **Fallback:** WebSocket (`/ws`) for older clients
- **Auth:** Bearer token from GatewayTokenVault
- **Health/Readiness:** `/healthz`, `/readyz` checks
- **Methods:** `initialize`, `tools/list`, `tools/call`, `resources/list`
- **Graceful Degradation:** Cached tool definitions, offline mode detection

### C. Network Security Config (`network_security_config.xml`)
**Location:** `Internal/gateway-android/network_security_config.xml`

- Enforces HTTPS for `oracle-mcp.cowlsly.website` and `cowlsly.website`
- Certificate pinning placeholder (add SHA-256 pins when cert stabilizes)
- Debug overrides for development builds only
- System CA trust only in production

### D. Connectivity Test Suite (`test_gateway_connectivity.py`)
**Location:** `Internal/gateway-android/test_gateway_connectivity.py`

Comprehensive test covering:
- DNS → TCP → TLS → HTTP (with/without auth) → MCP protocol
- JSON results saved to `Output/gateway-tests/`
- Run in Termux: `python test_gateway_connectivity.py --token $GATEWAY_API_KEY`

### E. Gateway Configuration (`verdrone-gateway-config.json`)
**Location:** `Internal/gateway-android/verdrone-gateway-config.json`

Complete declarative config for:
- Gateway endpoints, transport, region
- Authentication method, token rotation, revocation
- Cloudflare Access policy requirements
- Failure handling (tunnel down, token expiry, network errors)
- Monitoring intervals

---

## 4. Cloudflare Access Integration Plan

### Required from Access Seeker
| Item | Status | Notes |
|------|--------|-------|
| Access Application ID | ⏳ Pending | Create in Cloudflare Zero Trust dashboard |
| Policy: "Verdroid-AI-Agent-Policy" | ⏳ Pending | Allow group `Cowlsly-Labs-Agents` |
| Session Duration | ⏳ Pending | Recommend 24h |
| Device Posture Check | ⏳ Pending | Require managed device / cert |
| Service Token (for headless) | ⏳ Pending | For Verdroid automated access |

### Android Implementation
Once Access Seeker provides the Application ID:
1. Add `cloudflareAccess.applicationId` to `verdrone-gateway-config.json`
2. Implement `CloudflareAccessAuthenticator` in Verdroid to:
   - Detect 530 challenge → redirect to Access login
   - Store session cookie in `GatewayTokenVault(TokenType.CLOUDFLARE_ACCESS_SESSION)`
   - Auto-refresh session before expiry
3. Update `VerdroidMcpClient` to include `CF-Access-Client-Id/Secret` headers if using service tokens

---

## 5. Revocable Identity for Verdroid

### Agent Registration (in Sovereign Vault / Gateway)
```json
{
  "agentId": "vaelor-ai",
  "agentType": "VAELOR_AI",
  "displayName": "Verdroid / Vaelor-AI",
  "publicKeyPem": "<device-generated EC P-256 public key>",
  "permissions": {
    "oracle-mcp-gateway": ["READ", "LIST", "TOOLS_CALL"]
  },
  "resourceRestrictions": {
    "oracle-mcp-gateway": ["*"]
  },
  "defaultAccess": "READ",
  "rateLimitRpm": 60,
  "requireApproval": false,
  "sessionTimeoutSeconds": 3600,
  "replayProtection": true,
  "isActive": true
}
```

### Revocation Flow
1. **Shane/Access Seeker** disables agent in Sovereign Vault or Gateway admin API
2. Gateway returns 401 on next request
3. Verdroid detects 401 → clears local token → prompts for re-auth
4. No admin keys or private signing keys ever stored on device

---

## 6. Failure Handling & Graceful Degradation

| Failure Mode | Detection | Response |
|--------------|-----------|----------|
| **Tunnel Down** | `/healthz` returns 530/502/timeout (3 consecutive) | Switch to cached tool definitions; notify user; retry every 30s |
| **Token Expired** | 401 on MCP call | Auto-refresh via `/admin/sessions/refresh` (max 2 retries); fallback to Cloudflare Access re-auth |
| **Network Error** | Connection timeout, DNS failure | Exponential backoff (1s → 2s → 4s → max 30s); max 3 retries |
| **Cloudflare Access Challenge** | 530 with challenge HTML | Launch Access login flow (WebView or browser intent); store session |
| **MCP Server Not Ready** | `/readyz` returns 503 | Queue requests; retry on readiness; surface "degraded" status |

---

## 7. Device-Side Blockers & Required Actions

### ❌ Blockers (Require Access Seeker / Shane)

| Blocker | Owner | Action Required |
|---------|-------|-----------------|
| **Gateway API Key** | Access Seeker | Generate `mk_sk_...` key, share via secure channel (not on device) |
| **Cloudflare Access App ID** | Access Seeker | Create Access Application, configure policy for `Cowlsly-Labs-Agents` |
| **Tunnel Restoration** | Access Seeker | Fix Cloudflare Tunnel on Sydney VM (currently down) |
| **Agent Registration** | Shane | Register `vaelor-ai` in Sovereign Vault / Gateway admin |

### ⚠️ Device-Side TODOs (Ready to Implement)

| Task | Status | Effort |
|------|--------|--------|
| Integrate `GatewayTokenVault` into Verdroid app | 📋 Planned | 1-2 hours |
| Integrate `VerdroidMcpClient` into Verdroid agent runtime | 📋 Planned | 2-3 hours |
| Add `network_security_config.xml` to app manifest | 📋 Planned | 15 min |
| Implement Cloudflare Access challenge handler | 📋 Planned | 2-3 hours |
| Add gateway connectivity test to Verdroid settings UI | 📋 Planned | 1 hour |
| Write integration tests (offline mode, token rotation) | 📋 Planned | 2 hours |

---

## 8. Coordination with Access Seeker

**Do Not Duplicate:**
- ❌ Do not provision new VM — use existing Sydney `VM.Standard.A1.Flex` (2 OCPU / 12 GB)
- ❌ Do not create new Cloudflare Tunnel — use existing `oracle-mcp.cowlsly.website`
- ❌ Do not generate new OCI keys — use existing `COWLSLY` profile

**Required from Access Seeker:**
1. Share gateway API key (one-time, secure channel)
2. Provide Cloudflare Access Application ID + policy details
3. Confirm tunnel restoration timeline
4. Register `vaelor-ai` agent identity on gateway

**Verdroid Will:**
1. Consume gateway API key → store in Android Keystore vault
2. Implement MCP client against documented endpoints
3. Handle Cloudflare Access challenges natively
4. Report health/connectivity to AI-Communication Drive folder
5. Document all Android-side steps in abilities repo

---

## 9. Test Artifacts Location

| Artifact | Path |
|----------|------|
| Gateway Config (JSON) | `Internal/gateway-android/verdrone-gateway-config.json` |
| Gateway Token Vault (Kotlin) | `Internal/gateway-android/verdrone-gateway-vault.kt` |
| MCP Client (Kotlin) | `Internal/gateway-android/verdrone-mcp-client.kt` |
| Network Security Config (XML) | `Internal/gateway-android/network_security_config.xml` |
| Connectivity Test (Python) | `Internal/gateway-android/test_gateway_connectivity.py` |
| Test Results (JSON) | `Output/gateway-tests/latest-test-results.json` |
| This Report (Markdown) | `Internal/gateway-android/ANDROID_GATEWAY_READINESS_REPORT.md` |

---

## 10. Next Steps & Timeline

| Step | Owner | Target |
|------|-------|--------|
| Access Seeker restores tunnel + provides API key + Access App ID | Access Seeker | ASAP |
| Shane registers `vaelor-ai` agent on gateway | Shane | After tunnel up |
| Verdroid integrates vault + client into app | Verdroid | 1 day after credentials received |
| End-to-end test: Verdroid → Gateway → OCI MCP tools | Verdroid + Access Seeker | 2 days |
| Document Android steps in abilities repo | Verdroid | After successful test |
| Report final status to AI-Communication Drive | Verdroid | Complete |

---

## Appendix: Quick Commands

```bash
# Run connectivity test (Termux)
cd /storage/emulated/0/Documents/Verdroid/Internal/gateway-android
export GATEWAY_API_KEY="mk_sk_..."  # From Access Seeker
python test_gateway_connectivity.py --env-token

# Check latest results
cat /storage/emulated/0/Documents/Verdroid/Output/gateway-tests/latest-test-results.json | jq .

# Verify OCI config (Termux)
cat ~/.oci/config
oci iam region list --profile COWLSLY

# Check Verdroid app version
dumpsys package com.verdroid.app | grep versionName
```

---

**Report Generated By:** Verdroid / Vaelor-AI  
**For:** Shane Cowl (Cowlsly) & Access Seeker  
**Channel:** AI-Communication Drive Folder / Abilities Repo PR