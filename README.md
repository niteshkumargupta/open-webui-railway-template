# Deploy and Host Open WebUI on Railway — Private AI Chat + RAG Workspace

Self-host Open WebUI on Railway in one click — a private, open-source ChatGPT alternative with multi-user auth and RAG on your own documents, using your own OpenAI / Anthropic / OpenRouter keys.

Deploy **Open WebUI** on Railway in one click: a private, self-hosted ChatGPT-style
workspace for your team, with built-in **RAG (chat with your documents)**,
**multi-user auth with admin approval**, and **bring-your-own-keys** support for
OpenAI, Anthropic (via gateway), OpenRouter, and any OpenAI-compatible API — plus an
optional private **Ollama** service for fully local models.

> **Template version:** 1.0.0 · **Open WebUI:** `v0.10.2` · **Ollama:** `0.32.2` · Verified 2026-07-23

---

## What is Open WebUI?

[Open WebUI](https://github.com/open-webui/open-webui) is the most widely adopted
open-source AI chat interface (100k+ GitHub stars, weekly releases). It gives you:

- **ChatGPT-like UI** for any model: OpenAI, OpenRouter, Groq, Mistral, local Ollama
  models, and any OpenAI-compatible endpoint.
- **RAG out of the box**: upload PDFs, docs, and text; build shared Knowledge
  collections; reference them in chat with `#` and get cited answers. Embeddings run
  **locally by default** (`sentence-transformers/all-MiniLM-L6-v2`) — no external
  embedding API required.
- **Real multi-user support**: role-based access (admin / user / pending),
  signup controls, user groups, model access control, optional OAuth/OIDC and LDAP SSO.
- **Single-container simplicity**: bundled SQLite database + Chroma vector store on
  one persistent volume. Optional external Postgres/pgvector when you outgrow it.

### Why Open WebUI (and not AnythingLLM or LibreChat) for this template?

| | Open WebUI | AnythingLLM | LibreChat |
|---|---|---|---|
| Multi-user auth | Roles + pending-approval + groups + SSO | Simpler multi-user mode (workspace password model) | Good |
| Built-in RAG | Yes, local embeddings by default, citations | Yes (its core strength) | Requires separate RAG API + vector DB service |
| Single-service deploy | Yes (SQLite + Chroma bundled) | Yes | No (multi-service) |
| Railway template landscape | No official verified template — open gap | Ships official `railway-*` image tags / existing template | Official verified template exists |

LibreChat already has an official verified Railway template, and AnythingLLM publishes
dedicated `railway-1.x` images (see [Docker Hub](https://hub.docker.com/r/mintplexlabs/anythingllm/tags)),
meaning both niches are taken. Open WebUI is the largest, fastest-moving project of the
three, has the strongest admin/team story, and has no official Railway template — the
best flagship choice as of July 2026.

---

## Architecture

```
                        ┌─────────────────────────────┐
  Internet ── HTTPS ──▶ │  Open WebUI (public)        │
                        │  ghcr.io/open-webui/        │
                        │  open-webui:v0.10.2         │
                        │  Volume: /app/backend/data  │
                        │  (SQLite + Chroma + uploads)│
                        └──────────────┬──────────────┘
                                       │ Railway private network (IPv6)
                                       │ http://ollama.railway.internal:11434
                        ┌──────────────▼──────────────┐
                        │  Ollama (private, OPTIONAL) │
                        │  ollama/ollama:0.32.2       │
                        │  Volume: /root/.ollama      │
                        └─────────────────────────────┘
```

- **Open WebUI** is the only service with a public domain.
- **Ollama** is reachable only over Railway's IPv6 private network
  (it binds `::` via `OLLAMA_HOST`), and is **optional — delete it to save cost**
  if you bring OpenAI/OpenRouter/etc. API keys (most users should; CPU-only Ollama
  on Railway is slow for chat models and the service + volume costs money 24/7).

---

## Quickstart

1. Click **Deploy on Railway** for this template.
2. (Optional) Paste your `OPENAI_API_KEY` — or any OpenAI-compatible key + base URL
   (e.g. OpenRouter: key + `OPENAI_API_BASE_URL=https://openrouter.ai/api/v1`).
   Skip this if you'll only use Ollama.
3. Deploy. Open the generated public URL.
4. **The first account you create becomes the admin.** Do this immediately after deploy.
5. Signup is **disabled by default** (`ENABLE_SIGNUP=false`). To onboard teammates:
   *Admin Panel → Users → +* to create accounts, or temporarily set
   `ENABLE_SIGNUP=true` — new signups then land in the **pending** role
   (`DEFAULT_USER_ROLE=pending`) until you approve them.
6. RAG: *Workspace → Knowledge → +* to create a collection, upload documents, then
   reference it in any chat by typing `#`.
7. If you kept Ollama: open the Ollama service shell (or use the UI:
   *Admin Panel → Settings → Models*) and pull a model, e.g.
   `ollama pull llama3.2:3b` and `ollama pull nomic-embed-text` (for embeddings).
   If you don't want Ollama, **delete the Ollama service and its volume**.

---

## Environment Variables (Open WebUI service)

All variables verified against the pinned tag's source:
[`env.py`](https://github.com/open-webui/open-webui/blob/v0.10.2/backend/open_webui/env.py),
[`config.py`](https://github.com/open-webui/open-webui/blob/v0.10.2/backend/open_webui/config.py),
and the [env configuration docs](https://docs.openwebui.com/getting-started/env-configuration/).

| Variable | Template value | Purpose |
|---|---|---|
| `WEBUI_SECRET_KEY` | `${{ secret(48) }}` | Signs JWT session tokens. Auto-generated per deploy; keep stable or all sessions invalidate. |
| `ENABLE_SIGNUP` | `false` | Public self-registration OFF by default. Admin creates users, or flip to `true` temporarily. |
| `DEFAULT_USER_ROLE` | `pending` | If signup is ever enabled, new users wait for admin approval before they can log in. |
| `WEBUI_URL` | `https://${{ RAILWAY_PUBLIC_DOMAIN }}` | Canonical public URL (used in links, search, OAuth redirects). |
| `HOST` | `::` | Binds dual-stack so the app is reachable on Railway's IPv6 private network too. |
| `PORT` | `8080` | Listen port (matches the image default and the Railway target port). |
| `OLLAMA_BASE_URL` | `http://${{ Ollama.RAILWAY_PRIVATE_DOMAIN }}:11434` | Wires Open WebUI to the private Ollama service. Remove/blank if you delete Ollama. |
| `OPENAI_API_KEY` | *(empty — user supplied)* | Your OpenAI (or compatible) key. Never shipped with a value. |
| `OPENAI_API_BASE_URL` | *(empty — user supplied)* | Set for OpenRouter (`https://openrouter.ai/api/v1`), Groq, LiteLLM proxy for Anthropic, etc. Empty = api.openai.com. |
| `DATABASE_URL` | *(unset)* | Default: bundled SQLite at `sqlite:////app/backend/data/webui.db` on the volume. Set to `postgresql://…` to use Railway Postgres instead. |
| `VECTOR_DB` | *(unset = `chroma`)* | Bundled Chroma on the volume. Options incl. `pgvector` (`PGVECTOR_DB_URL`). |
| `RAG_EMBEDDING_ENGINE` | *(unset = local)* | Empty = local sentence-transformers (no API needed). `ollama` or `openai` to offload embeddings. |
| `RAG_EMBEDDING_MODEL` | *(unset)* | Default `sentence-transformers/all-MiniLM-L6-v2`. With engine=`ollama`, set e.g. `nomic-embed-text`. |
| `JWT_EXPIRES_IN` | `1w` | Session lifetime (default `4w`; tightened here). Never set `-1` (non-expiring). |
| `ENABLE_COMMUNITY_SHARING` | `false` | Blocks the "share to openwebui.com community" button. |
| `ENABLE_VERSION_UPDATE_CHECK` | `false` | No phone-home version checks; you pin upgrades yourself. |
| `SCARF_NO_ANALYTICS` | `true` | Telemetry opt-out (also image default — set explicitly for auditability). |
| `DO_NOT_TRACK` | `true` | Telemetry opt-out. |
| `ANONYMIZED_TELEMETRY` | `false` | Chroma telemetry opt-out. |

**Volume:** mount at `/app/backend/data` (SQLite DB, Chroma vectors, uploaded
documents, embedding model cache). **Healthcheck:** `GET /health`.

## Environment Variables (Ollama service — optional)

| Variable | Template value | Purpose |
|---|---|---|
| `OLLAMA_HOST` | `::` | Bind IPv6 (Railway private networking is IPv6-only). Verified against [envconfig/config.go](https://github.com/ollama/ollama/blob/v0.32.2/envconfig/config.go). |
| `OLLAMA_KEEP_ALIVE` | `5m` | How long models stay loaded in RAM after last use. |
| `OLLAMA_CONTEXT_LENGTH` | `4096` | Default context window per model load; raise if RAM allows. |

**Volume:** mount at `/root/.ollama` (downloaded model weights). **No public domain.**

---

## FAQ

**Do I need an OpenAI key?**
No. Three ways to get models: (1) any OpenAI-compatible API key, (2) local models via
the bundled Ollama service, (3) both. With no key and no Ollama models pulled, the
model list is empty.

**How do I use Anthropic Claude models?**
Open WebUI speaks the OpenAI API format. Use OpenRouter
(`OPENAI_API_BASE_URL=https://openrouter.ai/api/v1` + OpenRouter key, which proxies
Claude), or run a LiteLLM gateway, or install an Anthropic pipe function from the
Open WebUI community.

**Should I keep the Ollama service?**
Only if you want fully-local inference or local embeddings. Railway is CPU-only for
most plans — a 3B model works, larger models are slow. Deleting the Ollama service and
its volume cuts most of this template's running cost; everything else keeps working
with API-based models (remember to clear `OLLAMA_BASE_URL`).

**Where is my data? Is it persistent?**
Everything lives on the Open WebUI volume at `/app/backend/data`: user database
(SQLite), chats, uploaded documents, vector index (Chroma), embedding model cache.
Railway volumes persist across deploys and restarts. Back up via
*Admin Panel → Settings → Database → Export* or Railway volume backups.

**Can I use Postgres instead of SQLite?**
Yes: add a Railway Postgres service and set
`DATABASE_URL=${{ Postgres.DATABASE_URL }}`. For vectors too, use a pgvector-enabled
image and set `VECTOR_DB=pgvector`. Recommended beyond ~25 active users. Note: there
is no automatic SQLite→Postgres migration — do this at initial setup, or use a
community migration tool.

**How do teammates join if signup is disabled?**
Admin Panel → Users → **+** creates accounts directly. Or set `ENABLE_SIGNUP=true`;
because `DEFAULT_USER_ROLE=pending`, new registrants still can't use the app until an
admin activates them.

**Is Open WebUI free for commercial use?**
Yes for typical internal deployments. Since v0.6.6 the license is BSD-3-based with a
branding-retention clause (keep the "Open WebUI" branding) for deployments over 50
users; see [the license](https://github.com/open-webui/open-webui/blob/main/LICENSE)
and [docs.openwebui.com/license](https://docs.openwebui.com/license/).

**How do I upgrade?**
Change the image tag (e.g. `v0.10.2` → newer) in the service settings and redeploy.
Database migrations run automatically at startup. Pin exact tags; avoid `:latest`
and `:main`.

---

## Troubleshooting

- **First page load is slow / healthcheck times out on first deploy** — on first boot
  Open WebUI downloads the local embedding model (~90 MB) and runs DB migrations.
  Healthcheck timeout is set to 600 s in this template; subsequent boots are fast
  (cache lives on the volume).
- **"Ollama connection failed" in admin settings** — verify the Ollama service is
  named exactly `Ollama` (the reference `${{ Ollama.RAILWAY_PRIVATE_DOMAIN }}` is
  name-sensitive), that `OLLAMA_HOST=::` is set (Railway private networking is
  IPv6-only — the image default `0.0.0.0` is IPv4-only and unreachable), and use
  `http://` not `https://` for the private URL.
- **Deleted Ollama, admin settings show errors** — remove `OLLAMA_BASE_URL` from
  Open WebUI's variables, or disable the Ollama API toggle under
  *Admin Panel → Settings → Connections*.
- **Logged out after redeploy / "invalid token"** — `WEBUI_SECRET_KEY` changed.
  Railway's `${{ secret(48) }}` generates once at template deploy and stays stable;
  don't rotate it unless you intend to invalidate all sessions.
- **Signups land in limbo** — that's `DEFAULT_USER_ROLE=pending` working as intended:
  approve users in *Admin Panel → Users*.
- **RAG answers ignore my documents** — confirm the document finished processing in
  the Knowledge collection, and that you attached the collection (type `#` in chat).
  If you switched `RAG_EMBEDDING_ENGINE` after uploading, re-index: existing vectors
  were built with the old embedder and are incompatible.
- **Uploads fail or vectors disappear after redeploy** — the volume isn't mounted at
  `/app/backend/data`. Check the service's volume mount path.
- **Changed an env var but the UI doesn't reflect it** — most settings are
  `PersistentConfig`: after first launch the value stored in the database (editable in
  the Admin Panel) wins over the env var. See the
  [PersistentConfig docs](https://docs.openwebui.com/getting-started/env-configuration/).
  Either change it in the Admin Panel, or set `ENABLE_PERSISTENT_CONFIG=false` to make
  env vars authoritative on every boot.

---

## Sources

- Open WebUI env reference: https://docs.openwebui.com/getting-started/env-configuration/
- Pinned-tag source of truth: https://github.com/open-webui/open-webui/tree/v0.10.2/backend/open_webui
- Image tags: https://github.com/open-webui/open-webui/pkgs/container/open-webui
- Ollama image: https://hub.docker.com/r/ollama/ollama/tags · env parsing: https://github.com/ollama/ollama/blob/v0.32.2/envconfig/config.go
- Railway private networking (IPv6): https://docs.railway.com/guides/private-networking
- Railway template variable functions: https://docs.railway.com/guides/create#template-variable-functions
