# SECURITY — Private AI Chat + RAG Workspace (Open WebUI on Railway)

Threat model and hardening notes for this template. Pinned versions:
`ghcr.io/open-webui/open-webui:v0.10.2`, `ollama/ollama:0.32.2` (verified 2026-07-23).

---

## 1. Threat model

### Assets
- **Chat history & uploaded documents** (often the most sensitive thing in the
  system — internal docs are the point of a RAG workspace), stored on the volume at
  `/app/backend/data` (SQLite DB, Chroma vectors, raw uploads).
- **Provider API keys** (OpenAI/OpenRouter/…): billing abuse if leaked.
- **User credentials & JWT sessions** signed with `WEBUI_SECRET_KEY`.
- **Admin account**: full control incl. all users' chats visibility settings,
  model access, tool/function execution.

### Trust boundaries
| Boundary | Exposure | Controls in this template |
|---|---|---|
| Internet → Open WebUI | Public HTTPS (Railway edge TLS) | Auth required (`WEBUI_AUTH=true` default); signup disabled; pending-role default; JWT 1w expiry |
| Open WebUI → Ollama | Railway IPv6 private network only | **No public domain on Ollama** — this is the critical control; Ollama has no built-in auth |
| Open WebUI → provider APIs | Outbound HTTPS | Keys are user-supplied env vars, never template defaults |
| App → telemetry endpoints | Outbound | Scarf/Chroma/version-check/community-sharing all disabled |

### Main threats & mitigations
1. **Account takeover / rogue signup.** `ENABLE_SIGNUP=false` ships by default; even
   if re-enabled, `DEFAULT_USER_ROLE=pending` forces admin approval. The first-ever
   signup becomes admin — **create the admin account immediately after deploy**,
   before sharing the URL. If the URL leaked before you registered, redeploy fresh.
2. **Session forgery.** `WEBUI_SECRET_KEY=${{ secret(48) }}` — 48 chars of Railway
   platform entropy, unique per deploy, never a shipped default. Rotate it to force
   global logout after a suspected compromise.
3. **Exposed Ollama.** Ollama has **no authentication**. Anyone reaching :11434 can
   run inference on your dime and read/pull/delete models. Never generate a public
   domain for the Ollama service. The private network is scoped per Railway
   project/environment.
4. **Prompt injection via RAG documents / web content.** Uploaded documents feed the
   model; a malicious document can attempt data exfiltration through tool calls or
   markdown. Restrict who can create Knowledge collections (Admin Panel → user group
   permissions), and be deliberate about enabling Tools/Functions — **community
   functions are arbitrary Python running in the server process; import only code you
   have reviewed.**
5. **API key leakage.** Keys entered via Railway variables or the Admin Panel are
   held server-side (DB/env), not exposed to end-user browsers. Don't paste keys in
   chats. Scope/limit keys at the provider (spend caps, model allowlists).
6. **Data-at-rest exposure.** Railway volumes are managed storage; access is via
   your Railway account. Protect the Railway account itself with 2FA — anyone with
   project access can read the volume, env vars, and logs.
7. **Supply chain.** Both images are pinned to immutable version tags from official
   publishers (ghcr.io/open-webui, docker.io/ollama), not `latest`. Review
   changelogs before bumping. Open WebUI runs weekly releases including security
   fixes — check https://github.com/open-webui/open-webui/releases monthly.

### Explicit non-goals / residual risks
- Admins are fully trusted (they can manage users, models, and server-side tools).
- No end-to-end encryption of chats: operators with Railway project access can read
  the database. Don't use this for data your platform team may not see.
- LLM output is untrusted content; this template cannot prevent model hallucination
  or provider-side logging (check your provider's data retention terms; OpenRouter
  and OpenAI both offer opt-outs).
- DoS/scraping: Railway's edge provides TLS, not a WAF. For a stricter posture, put
  the app behind your SSO (see below) or Cloudflare.

## 2. Hardening defaults shipped in this template

| Control | Value | Why |
|---|---|---|
| `ENABLE_SIGNUP` | `false` | No open registration |
| `DEFAULT_USER_ROLE` | `pending` | Approval gate if signup is enabled |
| `WEBUI_SECRET_KEY` | `${{ secret(48) }}` | Strong, generated, non-default |
| `JWT_EXPIRES_IN` | `1w` | Down from upstream 4w; never `-1` |
| Ollama networking | Private only, `OLLAMA_HOST=::` | Unauthenticated service kept off the internet |
| Provider keys | Empty, user-supplied | No shipped credentials |
| `SCARF_NO_ANALYTICS=true`, `DO_NOT_TRACK=true`, `ANONYMIZED_TELEMETRY=false` | set | No usage telemetry |
| `ENABLE_VERSION_UPDATE_CHECK=false` | set | No phone-home |
| `ENABLE_COMMUNITY_SHARING=false` | set | No "share to openwebui.com" |
| Image tags | Exact pins | Reproducible, reviewable upgrades |
| Persistence | Volume at `/app/backend/data` | No data loss on redeploy (availability is a security property) |

## 3. Recommended further hardening (operator actions)

1. **Create the admin account immediately after first deploy.**
2. **Turn on Railway 2FA** for every project member.
3. **SSO instead of passwords**: Open WebUI supports OIDC/OAuth
   (`ENABLE_OAUTH_SIGNUP`, `OAUTH_CLIENT_ID/SECRET`, `OPENID_PROVIDER_URL`, and
   `ENABLE_LOGIN_FORM=false` once SSO works — see
   https://docs.openwebui.com/features/sso/). Combine with
   `OAUTH_ALLOWED_DOMAINS` to restrict to your company domain.
4. **Postgres for >~25 users**: set `DATABASE_URL` to a Railway Postgres; enables
   point-in-time backups independent of the app volume.
5. **Backups**: schedule Railway volume backups; periodically export the DB
   (Admin Panel → Database) off-platform.
6. **Model access control**: Admin Panel → Models → restrict expensive/capable
   models to specific groups; disable arbitrary "direct connections" for
   non-admins (Admin Panel → Settings → Connections).
7. **Disable what you don't use**: code execution/interpreter, web search, image
   generation, and Tools each expand the attack surface; leave off until needed.
8. **Provider-side limits**: spend caps + key-per-deployment so a leak is cheap to
   revoke.
9. **If you delete Ollama**, also remove `OLLAMA_BASE_URL` — dangling private URLs
   produce noisy connection errors that can mask real issues.

## 4. Reporting

- Open WebUI vulnerabilities: https://github.com/open-webui/open-webui/blob/main/SECURITY.md
- Ollama vulnerabilities: https://github.com/ollama/ollama/blob/main/SECURITY.md
- Railway platform: https://railway.com/legal/security (security@railway.com)
