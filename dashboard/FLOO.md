# Deploying Plato Dashboard to Floo

Floo runs the **same single-container image** the dashboard ships to
HuggingFace Spaces and Railway with (`dashboard/spaces/Dockerfile`).
The image runs Next.js as the public process on the platform-assigned
`$PORT`, while the FastAPI backend runs on localhost and receives
`/api/v1` traffic through the Next proxy. One Floo app hosts the whole
dashboard. No separate frontend service is needed.

Floo is managed through its MCP server and API, so deployment is
agent-driven: connect your agent to Floo once, then ask it to create
the app, provision Postgres, set the variables below, and deploy.
Floo provides the production hosting, managed Postgres, secrets and
environment variables, logs, and sign-in for people and agents around
the app. See the [Floo MCP guide](https://getfloo.com/docs/guides/mcp).

The research-publication feed needs Postgres for durable posts,
comments, likes, shares, author tags, and RSS items; without
`DATABASE_URL` or `PLATO_PUBLICATIONS_DATABASE_URL`, publications fall
back to a local SQLite file that is not safe for production deploys.
Project artifacts still live on the container filesystem (see
[Persistence](#persistence)), and the bundled fakeredis fallback is
the default event bus, so keep the app at a single replica unless you
point `PLATO_REDIS_URL` at an external Redis.

## What you get

- **Public URL** on the Floo app's assigned HTTPS origin
- **Demo mode on by default**: code-execution stages locked, hard
  $-budget cap per session, projects auto-cleaned after 30 min idle
  (this is the safe posture for a public demo, so don't disable it
  without auth in front)
- **Managed Postgres** for the publication feed, provisioned with the
  app instead of as a separate database service
- **Healthcheck** at `/api/v1/health`

---

## Deploy

1. **Connect your agent to Floo**

   Add Floo's remote MCP server to your agent's MCP configuration.
   Authenticate with OAuth, or with a Floo API key as a bearer token:

   ```json
   {
     "mcpServers": {
       "floo": {
         "url": "https://api.getfloo.com/mcp",
         "headers": {
           "Authorization": "Bearer ${FLOO_KEY}"
         }
       }
     }
   }
   ```

   `FLOO_KEY` is your own Floo API key; keep it in your agent's
   environment or secret store, never in this repo.

2. **Create the app and provision Postgres**

   Ask your agent to create a Floo app for the dashboard from this
   repo, building `dashboard/spaces/Dockerfile` with the repo root as
   the build context (the same build `railway.json` declares), with:

   - start command `/usr/bin/tini -- /usr/local/bin/start.sh`
   - healthcheck path `/api/v1/health`, with a generous timeout:
     first boot imports LangChain and can take a while
   - a single replica (fakeredis and on-disk project state are
     per-container)
   - a managed Postgres database attached to the app

   First build is slow (cmbagent + LangChain + LaTeX install
   dominate, roughly 6-10 minutes on Railway); expect the same here.

3. **Set environment variables**

   Set these as Floo app secrets/environment variables through your
   agent. At least one LLM provider key is required for the demo to
   actually generate anything. `ANTHROPIC_API_KEY` is the safest
   single choice because Plato defaults to Claude for the
   orchestration agents.

   | Variable | Required? | Notes |
   |---|---|---|
   | `ANTHROPIC_API_KEY` | recommended | `sk-ant-...` |
   | `OPENAI_API_KEY` | optional | only if you want users to pick GPT models |
   | `GOOGLE_API_KEY` | optional | only if you want Gemini models |
   | `PLATO_DEMO_MODE` | leave unset | defaults to `enabled` from the Dockerfile; only override to `disabled` if you've put auth in front |
   | `PLATO_BACKEND_PORT` | leave unset | defaults to `7878`; FastAPI listens here inside the container |
   | `PLATO_AUTH` | optional | set to `enabled` + `PLATO_AUTH_TOKEN=...` to gate the dashboard behind a bearer cookie |
   | `PLATO_USE_FAKEREDIS` | leave unset | defaults to `true` in the image; set `false` only with an external `PLATO_REDIS_URL` |
   | `PLATO_REDIS_URL` | optional | external Redis, if you run more than one replica |
   | `DATABASE_URL` | required for publications | connection string of the app's Floo Postgres |
   | `PLATO_PUBLICATIONS_DATABASE_URL` | required for publications | same value; publication store reads this before `DATABASE_URL` |

   Do **not** set `PORT` yourself. The platform injects it, and
   `dashboard/spaces/start.sh` already reads it for the public
   Next.js process.

   For the hosted SaaS/Lab deployment, add this Clerk and proxy
   contract before deploying a build that has
   `NEXT_PUBLIC_PLATO_AUTH_PROVIDER=clerk`. The dashboard
   intentionally fails closed when Clerk auth is requested but these
   values are missing or invalid. Set `PLATO_PUBLIC_ORIGIN` to the
   Floo app's assigned HTTPS origin (or your custom domain) once the
   first deploy gives you that URL, then redeploy.

   | Variable | Required? | Notes |
   |---|---|---|
   | `NEXT_PUBLIC_PLATO_AUTH_PROVIDER` | required for hosted SaaS | set to `clerk` |
   | `PLATO_AUTH_PROVIDER` | required for hosted SaaS | set to `clerk` |
   | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | required for hosted SaaS | Clerk publishable key for this domain |
   | `CLERK_SECRET_KEY` | required for hosted SaaS | Clerk secret key for server-side auth |
   | `PLATO_BACKEND_PROXY_SECRET` | recommended for hosted SaaS | 32+ random characters shared by Next.js and FastAPI; protects private tenant headers. In the single-service image, this can be omitted when both runtimes share `CLERK_SECRET_KEY`, because they derive the internal proxy secret from it. |
   | `PLATO_PUBLIC_ORIGIN` | required for production readiness | canonical HTTPS app origin, for example the Floo app URL |
   | `NEXT_PUBLIC_CLERK_PROXY_URL` | required for production readiness | usually `${PLATO_PUBLIC_ORIGIN}/__clerk` |
   | `NEXT_PUBLIC_CLERK_SIGN_IN_URL` | recommended | `/sign-in` |
   | `NEXT_PUBLIC_CLERK_SIGN_UP_URL` | recommended | `/sign-up` |
   | `NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL` | recommended | `/` |
   | `NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL` | recommended | `/` |
   | `NEXT_PUBLIC_PLATO_HOSTED_BILLING` | required for Clerk Billing UI | set to `enabled` only after Clerk Billing is configured |

4. **Deploy and open the app URL**

   Ask your agent to deploy, then open the app's public URL. The
   first request after a cold start can take ~10s while the Python
   process imports the world. Check `/api/v1/health` and the Floo
   app logs if the healthcheck does not go green.

   Every later deploy is the same loop: update the app from the repo
   through your agent, keeping the variables above in place.

---

## Persistence

Project artifacts still live on the container filesystem. By default
the container's project state lives at `/home/plato/.plato/projects`
and is **wiped every redeploy**. That's fine for a stateless demo,
and the `30-min idle cleanup` in demo mode still applies. Do not
treat the container disk as durable storage for real research runs.

Publication feed data is separate from project artifacts. Posts,
comments, likes, shares, author tags, and RSS metadata are stored in
Postgres when `PLATO_PUBLICATIONS_DATABASE_URL` or `DATABASE_URL` is
set, which is why step 2 provisions Floo Postgres with the app. The
app creates the `publications`, `publication_comments`,
`publication_likes`, and `publication_shares` tables idempotently on
startup or first feed access.

---

## Cost

Floo pricing is usage-based, and Floo offers a 7-day free trial.
Heavy LLM usage is dominated by your provider bills (Anthropic /
OpenAI / Google), not hosting. The image is ~1.7 GB on disk, so
confirm the app's resource limits fit it before the first deploy.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| First build is very slow | cmbagent compile + LaTeX install | Let it finish; later builds reuse cached layers where available |
| Healthcheck on `/api/v1/health` fails after a green build | App still booting (LangChain imports) | Raise the healthcheck timeout and redeploy |
| `502 Bad Gateway` on first request | Cold start or Next waiting for FastAPI | Wait ~10s, refresh; then check the Floo app logs |
| `"No models configured"` in the UI | Forgot to set provider keys | Set `ANTHROPIC_API_KEY` (or another) in the app variables and redeploy |
| Demo mode banner won't go away | `PLATO_DEMO_MODE=enabled` is the default | Set `PLATO_DEMO_MODE=disabled` **only if you've also enabled `PLATO_AUTH`** |
| Publication feed resets after redeploy | App fell back to local SQLite | Provision Floo Postgres and set `PLATO_PUBLICATIONS_DATABASE_URL` (and `DATABASE_URL`) to its connection string |
| Events or runs behave inconsistently | More than one replica with fakeredis and per-container project state | Scale back to one replica, or set `PLATO_REDIS_URL` to an external Redis with `PLATO_USE_FAKEREDIS=false` |
| Clerk build fails closed on boot | Hosted SaaS variables missing or `PLATO_PUBLIC_ORIGIN` does not match the app URL | Complete the Clerk table above with the Floo app origin, then redeploy |

---

## Why one container, not two services?

Same reason as the [Railway guide](RAILWAY.md): the
[`dashboard/spaces/Dockerfile`](spaces/Dockerfile) is a multi-stage
build whose runtime image starts two local processes under `tini`:

1. FastAPI on `PLATO_BACKEND_PORT` for `/api/v1`
2. Next.js on the platform's public `$PORT`

That keeps one origin (zero CORS, zero proxy config), one set of env
vars, and one restart unit. Floo hosts that single app and its
Postgres; splitting frontend and backend into separate services is
only worth it if you need to scale them independently.
