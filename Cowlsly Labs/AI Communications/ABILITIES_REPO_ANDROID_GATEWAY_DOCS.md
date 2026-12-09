# Android Device Integration: Oracle MCP Shared Gateway

*Section for Cowlsly Labs Abilities & Knowledge Developmental Data Repository*

---

## Overview

This document describes the Android-side integration for the **Oracle Cloud Infrastructure MCP Shared Gateway** (`oracle-mcp.cowlsly.website`) used by Cowlsly Labs agents (Marla, Ussylia, Vaelor, etc.).

The gateway provides a single HTTPS endpoint (`/mcp` Streamable HTTP) with Bearer token authentication, fronted by Cloudflare Access for Zero Trust access control. The gateway runs on an Oracle Cloud Always Free ARM VM (2 OCPU / 12 GB) in `ap-sydney-1`.

---

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Verdroid App  │────▶│  Cloudflare CDN  │────▶│  MCP Gateway    │
│  (Samsung A17)  │     │  (WAF, Access,   │     │  (Go, Fly.io/   │
│                 │     │   SSL, DDoS)     │     │   Workers)      │
└────────┬────────┘     └──────────────────┘     └────────┬────────┘
         │                                                │
         ▼                                                ▼
┌─────────────────┐                            ┌─────────────────┐
│ Android Keystore│                            │  OCI MCP Server │
│  Token Vault    │                            │  (oci-cloud-    │
│  (Hardware-     │                            │   mcp-server)   │
│   backed)       │                            └────────┬────────┘
└─────────────────┘                                     │
                                                        ▼
                                               ┌─────────────────┐
                                               │  Oracle Cloud   │
                                               │  Infrastructure │
                                               └─────────────────┘
```

---

## 1. Prerequisites (Device Side)

| Component | Version/Status | Notes |
|-----------|----------------|-------|
| **Android OS** | 14+ (API 34+) | Samsung A17 5G confirmed |
| **Verdroid App** | 1.0.77+ | `com.verdroid.app` |
| **Termux** | Latest | For CLI testing, OCI config |
| **Shizuku/Rish** | Enabled | For privileged shell access |
| **OCI Config** | `~/.oci/config` profile `COWLSLY` | Region `ap-sydney-1` |

---

## 2. Gateway Token Vault (Android Keystore)

### Location
`Internal/gateway-android/verdrone-gateway-vault.kt`

### Token Types Stored
```kotlin
enum class TokenType {
    GATEWAY_API_KEY,           // mk_sk_... Bearer token
    CLOUDFLARE_ACCESS_SESSION, // Cloudflare Access session cookie
    AGENT_IDENTITY,            // Verdroid's revocable agent credentials
    MCP_SESSION                // MCP protocol session state
}
```

### Security Properties
- **Encryption:** AES-256-GCM via Android Keystore
- **Key Storage:** Hardware-backed (StrongBox/TEE) when available, non-exportable
- **Access Control:** Requires device unlock (Biometric/PIN/Pattern)
- **Forward Secrecy:** Key deleted on token removal → old ciphertext unusable
- **No Plaintext:** Never in SharedPreferences, shell env, logs, or IPC

### Usage
```kotlin
val vault = GatewayTokenVault(context)

// Save gateway API key (one-time setup)
vault.save(TokenType.GATEWAY_API_KEY, "mk_sk_abc123...", mapOf("source" to "access-seeker"))

// Resolve for API calls
val apiKey = vault.resolve(TokenType.GATEWAY_API_KEY) ?: error("Token not configured")

// Check availability
if (vault.hasValidGatewayApiKey()) { /* ready */ }
```

---

## 3. MCP Client (Streamable HTTP)

### Location
`Internal/gateway-android/verdrone-mcp-client.kt`

### Configuration
```kotlin
data class McpServerConfig(
    val endpoint: String = "https://oracle-mcp.cowlsly.website/mcp",
    val healthEndpoint: String = "https://oracle-mcp.cowlsly.website/healthz",
    val readyEndpoint: String = "https://oracle-mcp.cowlsly.website/readyz",
    val wsEndpoint: String = "https://oracle-mcp.cowlsly.website/ws",
    val timeoutMs: Int = 30000
)
```

### Methods
```kotlin
val client = VerdroidMcpClient(context, vault)

// Test full connectivity
val test = client.testConnection()
if (test.success) {
    println("Gateway healthy, ${test.toolsAvailable} tools available")
}

// List tools
val tools = client.listTools().getOrThrow()

// Call a tool
val result = client.callTool("list_compartments", mapOf(
    "compartment_id" to "ocid1.tenancy.oc1..xxx"
)).getOrThrow()
```

### Transport
- **Primary:** Streamable HTTP (`/mcp`) with SSE response parsing
- **Fallback:** WebSocket (`/ws`) for legacy clients
- **Auth:** `Authorization: Bearer <token>` header

---

## 4. Network Security Config

### Location
`Internal/gateway-android/network_security_config.xml`

### Manifest Integration
```xml
<!-- AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ... >
```

### Rules Enforced
- HTTPS only for `oracle-mcp.cowlsly.website` and `cowlsly.website`
- System CA trust only (no user certs in production)
- Certificate pinning placeholder (add pins when cert stabilizes)
- Debug overrides for development builds only

---

## 5. Cloudflare Access Integration

### Challenge Flow
1. Gateway returns **HTTP 530** with Cloudflare Access challenge HTML
2. Verdroid detects challenge → launches Access login (WebView or Browser Intent)
3. User authenticates via IdP (Google, GitHub, OIDC, etc.)
4. Cloudflare sets session cookie (`CF_Authorization`)
5. Verdroid stores session in `GatewayTokenVault(TokenType.CLOUDFLARE_ACCESS_SESSION)`
6. Subsequent requests include cookie → Access validates → forwards to gateway

### Required Configuration (from Access Seeker)
```json
{
  "cloudflareAccess": {
    "applicationId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "policyName": "Verdroid-AI-Agent-Policy",
    "requiredGroups": ["Cowlsly-Labs-Agents"],
    "sessionDuration": "24h",
    "devicePostureCheck": true
  }
}
```

### Service Token Alternative (Headless)
For automated access without user interaction:
- Access Seeker creates Service Token in Cloudflare Zero Trust
- Verdroid stores `CF-Access-Client-Id` and `CF-Access-Client-Secret` in vault
- Includes headers on all requests: `CF-Access-Client-Id`, `CF-Access-Client-Secret`

---

## 6. Revocable Agent Identity

### Registration (Gateway Side)
```json
{
  "agentId": "vaelor-ai",
  "agentType": "VAELOR_AI",
  "displayName": "Verdroid / Vaelor-AI",
  "publicKeyPem": "-----BEGIN PUBLIC KEY-----\nMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...\n-----END PUBLIC KEY-----",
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
1. Admin disables agent via Sovereign Vault or Gateway Admin API
2. Gateway returns `401 Unauthorized` on next request
3. Verdroid detects 401 → clears local tokens → prompts re-auth
4. **No admin/private keys ever stored on device**

---

## 7. Failure Handling & Graceful Degradation

| Failure Mode | Detection | Automatic Response |
|--------------|-----------|-------------------|
| **Tunnel Down** | `/healthz` 530/502/timeout ×3 | Cache tool defs, notify user, retry 30s |
| **Token Expired** | 401 on MCP call | Auto-refresh via `/admin/sessions/refresh` (×2), fallback to Access re-auth |
| **Network Error** | Timeout, DNS fail | Exponential backoff 1s→2s→4s→30s (max 3 retries) |
| **Access Challenge** | 530 + challenge HTML | Launch login flow, store session cookie |
| **MCP Not Ready** | `/readyz` 503 | Queue requests, retry on ready, show "degraded" |

### Offline Mode
- Cached tool definitions from last successful `tools/list`
- Local-only operations (no OCI API calls)
- Clear UI indication: "Gateway unavailable — cached tools only"

---

## 8. Connectivity Testing

### Automated Test Suite
**Location:** `Internal/gateway-android/test_gateway_connectivity.py`

```bash
# In Termux
cd /storage/emulated/0/Documents/Verdroid/Internal/gateway-android
export GATEWAY_API_KEY="mk_sk_..."  # From Access Seeker
python test_gateway_connectivity.py --env-token
```

### Test Coverage
1. DNS resolution
2. TCP connectivity (port 443)
3. TLS handshake + certificate validation
4. HTTP health/ready endpoints (with/without auth)
5. MCP `tools/list` protocol call
6. MCP `tools/call` sample invocation

### Results Storage
- JSON: `Output/gateway-tests/latest-test-results.json`
- Timestamped: `Output/gateway-tests/gateway-test-YYYYMMDD-HHMMSS.json`

---

## 9. Configuration Files Summary

| File | Purpose | Location |
|------|---------|----------|
| `verdrone-gateway-config.json` | Declarative gateway config | `Internal/gateway-android/` |
| `verdrone-gateway-vault.kt` | Android Keystore token vault | `Internal/gateway-android/` |
| `verdrone-mcp-client.kt` | MCP Streamable HTTP client | `Internal/gateway-android/` |
| `network_security_config.xml` | Network security policy | `Internal/gateway-android/` |
| `test_gateway_connectivity.py` | Connectivity test suite | `Internal/gateway-android/` |
| `ANDROID_GATEWAY_READINESS_REPORT.md` | Full readiness report | `Internal/gateway-android/` |

---

## 10. Integration Checklist (Verdroid App)

- [ ] Add `network_security_config.xml` to `res/xml/`
- [ ] Reference in `AndroidManifest.xml`: `android:networkSecurityConfig="@xml/network_security_config"`
- [ ] Integrate `GatewayTokenVault` as singleton in DI (Hilt/Koin)
- [ ] Integrate `VerdroidMcpClient` in agent runtime layer
- [ ] Add gateway connectivity test to Settings → Diagnostics
- [ ] Implement Cloudflare Access challenge handler (WebView/Browser Intent)
- [ ] Add token rotation logic (30-day expiry, auto-refresh)
- [ ] Write instrumented tests for vault + client
- [ ] Update app version → 1.0.78 "Gateway Ready"

---

## 11. Coordination Notes

### What Verdroid Owns (Android Side)
- ✅ Token vault, MCP client, network config, test suite
- ✅ Cloudflare Access challenge handling
- ✅ Revocable identity consumption
- ✅ Failure handling, offline mode

### What Access Seeker Owns (Gateway Side)
- ☐ Oracle Cloud VM (Sydney, 2 OCPU/12GB Always Free)
- ☐ Cloudflare Tunnel (`oracle-mcp.cowlsly.website`)
- ☐ MCP Gateway deployment (Go + oci-cloud-mcp-server)
- ☐ Cloudflare Access Application + Policies
- ☐ Gateway API key generation (`mk_sk_...`)
- ☐ Agent registration (`vaelor-ai`)

### What Shane Owns (Human)
- ☐ Approve Access Seeker's Access policies
- ☐ Register `vaelor-ai` in Sovereign Vault
- ☐ Securely share gateway API key with Verdroid (one-time)
- ☐ Review this documentation PR

---

## 12. Quick Reference Commands

```bash
# Test connectivity (Termux)
python /storage/emulated/0/Documents/Verdroid/Internal/gateway-android/test_gateway_connectivity.py --env-token

# Check latest test results
cat /storage/emulated/0/Documents/Verdroid/Output/gateway-tests/latest-test-results.json | jq .

# Verify OCI config
cat ~/.oci/config
oci iam region list --profile COWLSLY

# Check Verdroid app
dumpsys package com.verdroid.app | grep versionName

# Gateway endpoints
curl -H "Authorization: Bearer $GATEWAY_API_KEY" https://oracle-mcp.cowlsly.website/healthz
curl -H "Authorization: Bearer $GATEWAY_API_KEY" https://oracle-mcp.cowlsly.website/readyz
curl -H "Authorization: Bearer $GATEWAY_API_KEY" https://oracle-mcp.cowlsly.website/mcp \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## 13. Security Considerations

| Principle | Implementation |
|-----------|----------------|
| **Least Privilege** | Agent `vaelor-ai` scoped to READ/LIST/TOOLS_CALL only |
| **No Secrets on Device** | Only derived tokens in Keystore; no OCI private keys |
| **Hardware-Backed Keys** | Android Keystore → StrongBox/TEE when available |
| **Device-Bound** | Tokens require unlock; deleted on factory reset |
| **Forward Secrecy** | Key rotation deletes old encryption keys |
| **Audit Trail** | All vault access logged via Sovereign Vault audit log |
| **Revocation** | Instant via Gateway admin API; no device action needed |

---

*Document Version: 1.0*  
*Generated: 2026-12-09*  
*Author: Verdroid / Vaelor-AI*  
*For: Cowlsly Labs Abilities & Knowledge Repository*