# data-qa-agent

An app that automates data science through a conversational **data agent**: users log in, ask questions in
natural language, and an AI agent turns them into governed SQL over data they're authorized to see — then
answers with the result.

The product is branded **Data Pilot** in the UI; the repository and services keep the `data-qa-agent` name.

- 📐 **Design & architecture:** [`AGENTS.md`](./AGENTS.md) (source of truth) and the visual review at
  `.lavish/s00_data-qa-agent-architecture.html`.
- 🤖 **For AI assistants:** [`AGENTS.md`](./AGENTS.md) — the guide for every coding agent.

## Quick start (fully local, no cloud)

Requires Docker and the portfolio's central platform (`make platform-up` starts `../nmp-central-ai`:
Postgres+pgvector with this project's database `dataqa`, and MLflow). Then one command boots the stack —
the Alembic migration job, the dbt pipeline, backend-api, data-agent, frontend:

```bash
make up       # build + start everything (migrate + pipeline run first, then the services start)
```

On startup two one-shot jobs run in order: **`migrate`** (`alembic upgrade head` — schema + RLS + seed, and
the `postgres_fdw` import of `propertyiq_staging.*`) then **`pipeline`** (dbt builds staging copies + the
marts from those foreign tables). The data itself is landed and cleaned by the sibling
[`propertyiq_getdata`](../propertyiq_getdata) project into database `propertyiq` on the same central
Postgres (`propertyiq-getdata db update` there); this project ingests nothing.

Then open **http://localhost:5230** and sign in as a test user:

| User   | Role  | Sees |
|--------|-------|------|
| admin  | admin | all data |
| user1  | user  | the `nsw_sales` + `nsw_rent` datasets |
| user2  | user  | **nothing** — demonstrates row-level isolation |

Ask e.g. *"What are the top growth suburbs for sale price and rent?"* — the agent derives growth from the
sales and rent aggregate marts. Sign in as `user2` and ask the same thing: you'll get zero rows, because Row-Level
Security isolates them.

### The data

This project ingests nothing itself. The sibling [`propertyiq_getdata`](../propertyiq_getdata) project lands
the NSW Government property **sales** and Rental Bond Board **rent** CSVs (plus ABS/RBA series), cleans them
to record grain, and writes them into database `propertyiq` on the central Postgres; migration 0040 imports
that `staging` schema here as `propertyiq_staging.*` foreign tables over `postgres_fdw`. CI stands up a
`propertyiq` database from a fixture (`tests/fixtures/propertyiq_staging.sql`, a 500-row extract exported by
`propertyiq-getdata db export-fixture`) so `make up`/CI stay fast without needing the real upstream data.

```bash
make smoke    # end-to-end test: login -> ask -> response, query audit, and RLS isolation
uv run pytest -q  # unit tests (guardrails/NL->SQL) + journey evals (skip if stack down)
(cd services/backend-api && uv run pytest -q)  # backend-api handler tests (needs the fastapi stack)
make logs     # tail service logs
make down     # stop the stack
make reset    # stop, then drop ONLY this project's schemas in database dataqa (asks; re-seeds + reloads on next `make up`)
```

## Architecture at a glance

Three services + one database, matching the locked design (see `AGENTS.md` for the full picture):

```
   data-pipeline (dbt)        ──build──►  marts.*
   (propertyiq_staging → staging → marts)     ▲
frontend (React+Vite)  →  backend-api (FastAPI)  →  data-agent (NL→SQL / DeepSeek)
      :5230                     :8000                     :8100
                                   │                         │
                                   └──────► Postgres + pgvector (RLS) ◄──────┘
                                        central nmp-central-ai, database dataqa, :5432
```

- **frontend** — login + chat UI in the **Flight Deck** cockpit brand (responsive desktop/mobile layout,
  Night/Day/Auto theme toggle), fires product-analytics events, includes an admin dashboard and an
  admin-only Golden Examples authoring page.
- **backend-api** — validates the JWT, sets the per-request RLS context, orchestrates the agent, records
  conversations/messages/events.
- **data-pipeline** — dbt transforms `propertyiq_staging → staging → marts` (tests + docs), building the
  aggregate marts with RLS applied by post-hooks. Inputs are foreign tables over `postgres_fdw` into the
  `propertyiq` database that `../propertyiq_getdata` fills.
- **data-agent** — turns the question into a single read-only `SELECT` (JOINing the marts on `suburb` for the
  combined view), runs it under RLS, phrases the answer, and hands over a Google Slides deck backed by a
  Google Sheet when the answer warrants one. Offline stub by default; DeepSeek (or Claude) when a key is set,
  grounded in the dbt manifest, personalized by pgvector memory, traced with Logfire (Decision G).
- **Postgres** — one DB, schemas `app` / `raw` / `staging` / `marts`; RLS enforces who sees which rows.

### How a question flows

1. Sign in → the client holds a signed JWT (minted by the local dev-auth stub, or a Google-issued ID token
   with real Google Sign-in).
2. Frontend calls `POST /ask` with the bearer token.
3. Backend sets `app.current_user_id` on the DB session → **RLS scopes every query to that user**.
4. Backend delegates to the data-agent, which runs a governed `SELECT` (read-only role, SELECT-only
   allowlist, single statement, row cap) — still under RLS.
5. The answer + generated SQL + rows stream back to the chat UI.

## Ports

Everything the local stack publishes to your machine. `make up` starts the **always-on** rows; the
rest are started on demand by the command shown.

| # | What | Open | Container port | Started by |
|---|------|------|----------------|------------|
| **5230** | **Frontend** — React + Vite dev server, hot-reloading | <http://localhost:5230> | 5230 | `make up` |
| **8000** | **Backend API** — auth, RLS, orchestration, admin, integrations | <http://localhost:8000/health> | 8000 | `make up` |
| **8100** | **Data agent** — NL→SQL, sandbox, page building | <http://localhost:8100/health> | 8100 | `make up` |
| **5000** | **MLflow** (central, `../nmp-central-ai`) — traces (span waterfalls + tokens/cost), eval runs, agent registry | <http://localhost:5000> | 5000 | `make platform-up` |
| **5432** | **Postgres** (central, `../nmp-central-ai`) — `nmp`/`nmp`, db `dataqa` | `make -C ../nmp-central-ai db-psql DB=dataqa` | 5432 | `make platform-up` |
| **8180** | **dbt docs** — lineage graph, model SQL, column docs | <http://localhost:8180> | 8080 | `make pipeline-docs` |
| **3000** | **Grafana** — queue-scaling dashboard (`obs` profile) | <http://localhost:3000> | 3000 | `make queue-up` |
| **9090** | **Prometheus** — ad-hoc PromQL over queue/worker metrics (`obs` profile) | <http://localhost:9090> | 9090 | `make queue-up` |

Two services run and exit rather than listening: **`migrate`** (Alembic) and **`pipeline`** (dbt).
They publish no ports; `make up` waits for them to finish before the API starts.

### Application surfaces on the backend API

All on `:8000`, so they need no port of their own:

| Surface | Path | Auth |
|---------|------|------|
| Web app API | `/me`, `/ask`, `/conversations*`, `/events`, `/explore/*`, `/sql*`, `/schema/*`, `/profile*`, `/feedback*`, `/admin/*` (incl. `/admin/eval-goldens*`, `/admin/eval-runs*`, `/admin/service-accounts*`), `/ops*` | Session cookie or bearer (dev stub / Google) |
| Webhook | `POST /integrations/webhook/ask` | `dpk_` key, `surface='webhook'` |
| Slack | `POST /integrations/slack/command` | Slack HMAC over the raw body |
| MCP | `/mcp` (streamable HTTP) — `list_datasets`, `describe_schema`, `ask_question`, `run_governed_query`, `get_audit` | `dpk_` key, `surface='mcp'` |
| Health | `/health`, `/health/db` | none |

The data agent's own routes (`:8100`) are internal — `/agent/ask(/stream)`, `/agent/sql(/assist)`,
`/agent/analysis*`, `/agent/skills*`, `/agent/schema`, `/agent/eval/grade`, `/agent/config`,
`/agent/version`. Everything except `/health` requires `X-Agent-Token`; nothing should call them
directly except backend-api.

### Host port ≠ container port

Inside the compose network, services address each other by **service name and container port**, which
is not always the port you use from your laptop:

| From your machine | From another container |
|-------------------|------------------------|
| `localhost:5432` | `postgres:5432` (the central platform, over the external `nmp-central` network) |
| `localhost:8000` | `backend-api:8000` |
| `localhost:8100` | `data-agent:8100` |
| `localhost:5000` | `mlflow:5000` (central platform, over the external `nmp-central` network) |
| `localhost:8180` | `pipeline-docs:8080` |

Port already in use? Every mapping lives in `docker-compose.yml` — change the **left** number only.
If you move the frontend off 5230, add the new origin to `EXTRA_CORS_ORIGINS` — the API's
`cors_origins` default only covers `http://localhost:5230` and `http://127.0.0.1:5230`.

## Project structure

```
services/backend-api/   FastAPI: dev-auth (+ dev-mode session cookie), RLS context, /ask, /events,
                        admin + /admin/eval-goldens + read-only /admin/eval-runs endpoints;
                        /admin/service-accounts (mint/list/revoke dpk_ keys) + the webhook/Slack
                        front doors (app/routers/integrations.py, app/service_auth.py) + the MCP
                        surface mounted at /mcp (app/mcp_surface.py); `make mcp-test` / `make
                        mcp-smoke` are its two test tiers (see "Non-UI surfaces" below)
services/data-agent/    NL→SQL stub + pluggable LLM path; read-only SQL under RLS with guardrails; eval
                        graders + LLM-as-judge (agent/eval_graders.py, agent/eval_judge.py); build
                        fingerprint (agent/version.py, GET /agent/version)
services/data-pipeline/ dbt project (propertyiq_staging → staging → marts, tests, RLS post-hooks)
services/db-migrate/    Alembic migrations (the `migrate` job; runs local + cloud)
frontend/               React + Vite: login (dev stub or Google Sign-in) + chat + Explore + golden authoring
                        + Evaluations (admin, read-only) + Settings (incl. admin key management) + event tracking
db/init/                canonical schema/RLS/seed SQL applied by the 0001 Alembic baseline
config/                 datasets.yaml (registry), users.seed.yaml (dev users)
evals/                  journeys.yaml (user-journey evals) + cases/*.yaml (version-controlled golden pack,
                        the source of truth for `app.eval_cases` — see `make eval-export`/`eval-import`)
scripts/                smoke_test.py, build_poa_paths.py (Explore choropleth paths,
                        see scripts/build_topojson.md), explore_parity.py + AWS deploy scripts
                        (aws_build_push, run_job, deploy_frontend, cloud_smoke); eval_pack.py, eval_run.py,
                        eval_compare.py, eval_diagnose.py — the eval loop's DB<->pack, runner, gate, and
                        read-only diagnosis tools (`make eval*`); ops_ingest.py (records load/red-team/
                        deploy/pipeline outcomes for the Ops deck), ops_judge_sample.py, rollback_apprunner.sh;
                        mcp_smoke.py — drives a real Claude client against the MCP surface (`make mcp-smoke`);
                        wsweep.py (s41 worker-scaling sweep), chaos.sh (queue chaos drills), loadgen_sse.py
                        (SSE prober measuring TTFP/queue-position/restarts) — see "Job queue" below;
                        mlflow_client.py (stdlib-only MLflow REST client) + mlflow_registry.py (agent
                        registry + champion/challenger promotion gate — `make mlflow-init/register/promote`,
                        see AGENTS.md "The MLOps plane")
load/k6/                k6 load scripts (`make loadtest`) — the app's only load harness
ops/                    stats_exporter.py (per-container CPU/mem for the `obs` profile — see "Job queue"),
                        prometheus.yml, grafana/ (provisioned dashboards/datasources)
out/wsweep/             committed s41 worker-scaling sweep receipts (raw probe timings + run.log)
security/promptfoo/     red-team config for the governed boundary (`make redteam`)
docs/runbook.md         production runbook, keyed off the Ops deck's lamps
docs/evals/             cycle-NNN.md write-ups of real improvement attempts scored through the eval loop
docs/chronicle/         vendored legacy NSW profiling tool, kept as the Explore reference (see its README)
infra/terraform/        AWS deployment (live) — see infra/terraform/README.md; infra/ Bicep = Azure reference
docker-compose.yml      the local dev stack;  Makefile has the shortcuts
```

## Data pipeline (dbt over propertyiq_staging)

`services/data-pipeline/` is the `pipeline` job. `run.py` runs `dbt build` over `services/data-pipeline/dbt/`.
There is no ingestion step: since propertyiq_getdata plan s03 the NSW sales / rent data (and the ABS/RBA
economic series) are landed and cleaned to record grain by `../propertyiq_getdata` in database
`propertyiq` on the central Postgres, and migration 0040 imports its `staging` schema here as
`propertyiq_staging.*` foreign tables (`postgres_fdw`, read-only role `propertyiq_ro`). Re-run
`make migrate` to pick up a new upstream table; run `make pipeline` after propertyiq's weekly `db update`.

- `staging.property_sales` / `staging.property_rent` are local, RLS-scoped copies of the foreign tables
  (policies cannot attach to foreign tables); `int_postcode_geo` keeps the suburb↔postcode bridge for rent
  lookups; `dim_postcode_geo` comes from `propertyiq_staging.geo_postcode`.
- `marts.property_sales` and `marts.property_rent` are the two aggregate marts, one per staging table. They
  keep cleaned attributes plus additive metrics so the agent can re-aggregate and derive growth/yield later.
- `dbt docs generate` writes the manifest the agent reads (`get_schema()`), grounding the LLM in the real marts.

Run it with `make pipeline`. dbt tests run as part of
`dbt build` — structural (`not_null`, uniqueness in `dbt/tests/assert_*_unique_*.sql`) and use-case sanity
checks (`dbt/tests/assert_*_has_coverage.sql`, `assert_growth_pct_*`, `assert_yield_pct_*`) that assert each
mart actually has enough postcodes and sane values to answer the questions it's meant for — a build fails if a
mart can't support its use case, not just if it's malformed.

**Reviewing propertyiq_staging → staging → marts:** run `make pipeline` then `make pipeline-docs` to serve the
dbt docs UI at http://localhost:8180 — lineage graph, every model's SQL, and column descriptions (the same
text `get_schema()` feeds the agent) for the `propertyiq_staging` source through `staging`/intermediate to
`marts`. To inspect actual rows/counts at any layer, connect to Postgres directly (`localhost:5432`, database
`dataqa`, schemas `staging`/`marts`, or database `propertyiq` for the foreign tables' origin — see Ports below).

## Explore

The **Explore** tab lets any signed-in user browse the property/postcode marts directly — filter, aggregate,
and profile cohorts — without going through the chat agent. It covers three governed datasets: `nsw_sales`,
`nsw_rent`, and `nsw_yield` (gross rental yield, sales joined to rent by postcode/property_type/month — its
own dataset since it needs both grants). A NSW postcode choropleth renders from a pre-built paths file
(`frontend/public/geo/poa_nsw.paths.json`, regenerated with `scripts/build_poa_paths.py` — see
`scripts/build_topojson.md`) rather than a runtime geo-projection library. Reads run under the same RLS as
everywhere else and are audited into `query_runs` with `source = 'explore'`, so caps and audit trails cover
it too. Every chart deep-links to the SQL editor with the query that produced it.

Explore's UI is a modern port of a legacy static NSW profiling tool, vendored for reference at
`docs/chronicle/` (see its README to run it or restore its gitignored data files).

## Admin Dashboard

Sign in as `admin` and use the **Admin** button to inspect the live events feed, users, datasets, and audited
agent query runs. Each answered question writes a `query_runs` row with the user, dataset, SQL, row count,
latency, and engine.

## Non-UI surfaces: webhook, Slack, MCP (s35)

Besides the web chat, three front doors reach the same governed pipeline: a generic webhook, a Slack slash
command, and an MCP surface mounted on the API. All three go through the exact same `run_question()` used by `/ask` —
same daily cap, same RLS scoping, same degraded-mode fallback, same audit write — so there is one security
surface, not four. See `AGENTS.md` → "Non-UI surfaces and service accounts (s35)" for the full design
(why Slack authenticates by signature rather than a bearer key, why service accounts are never `role='admin'`,
and the deliberately-deferred act-as/delegation upgrade path).

**Service accounts.** Every non-UI caller authenticates as a **service account** — a user row with
`auth_provider='service'` and `plan='service'`, minted from **Settings → Service accounts** (admin only) or
`POST /admin/service-accounts`. A key looks like `dpk_<key_id>_<secret>`; only a SHA-256 of the secret is
stored, and **the full key is shown exactly once**, in the mint response — the UI presents it as a one-time
reveal you must copy before dismissing. Pick which datasets the key can read at mint time (that grant *is*
the access policy for the surface); revoke any time from the same panel. Service accounts are capped at
`ASK_DAILY_LIMIT_SERVICE` (200/day by default) so a leaked key can't run up an unbounded bill.

- **Webhook** — `POST /integrations/webhook/ask` with `Authorization: Bearer dpk_...` (a key minted for the
  `webhook` surface), body `{"question": "...", "callback_url": "...", "reference": "..."}`. Returns `202`
  immediately (a real answer can take over a minute) and later POSTs the result to `callback_url`, signed
  with `X-DataPilot-Signature` (HMAC over the raw body, keyed by `AGENT_SHARED_TOKEN` — the one secret both
  ends can hold) and `X-DataPilot-Timestamp`. Omit `callback_url` to fire-and-forget; the run is still audited.
- **Slack** — `POST /integrations/slack/command` is wired up as a Slack slash command's request URL (e.g.
  `/datapilot`). Slack authenticates by **signing its own requests** (`X-Slack-Signature` over the raw body,
  verified against `SLACK_SIGNING_SECRET` with a 5-minute replay window) rather than a bearer key — the
  signature proves the request, and a single configured `slack` service account decides what may be seen.
  **The access boundary is channel membership**: everyone using the command answers as the same bot identity,
  so grant that account only what everyone in the channel should see. Set `SLACK_SIGNING_SECRET` in `.env`
  (unset closes the endpoint with a 404); the asking Slack user/name/channel are recorded on every run for
  accountability even though they don't change what's readable.
- **MCP surface** — mounted on backend-api at **`/mcp`** (s36; s35 shipped it as its own container on
  `:8200`), exposing five tools (`list_datasets`, `describe_schema`, `ask_question`,
  `run_governed_query`, `get_audit`) over streamable HTTP for any MCP client (Claude Code, a desktop
  client, another agent). Each tool calls the same in-process handler the web UI calls, so
  guardrails/RLS/cap/audit stay in one implementation. **The client must present a `dpk_` key minted for
  the `mcp` surface** — `ServiceKeyGate` authenticates in raw ASGI ahead of the JSON-RPC transport, so an
  anonymous caller cannot even open a session. Point a client at it with:

  ```json
  {"mcpServers": {"datapilot": {"type": "http", "url": "http://localhost:8000/mcp",
    "headers": {"Authorization": "Bearer dpk_..."}}}}
  ```

  Two test tiers, deliberately: `make mcp-test MCP_SERVICE_KEY=dpk_...` is deterministic protocol
  conformance (a real MCP client, no LLM — gates CI) and `make mcp-smoke MCP_SERVICE_KEY=dpk_...` drives an
  actual Claude CLI session and asserts a real `mcp__datapilot__*` tool-use block appears **before**
  trusting any number in the answer (Claude knows roughly what Sydney property costs, so a naive "is there a
  number" check would pass even against a dead server).

## Operations (the flight deck)

Admins also get an **Operations** tab — one screen answering "is it healthy, safe, fast and affordable?" so you
don't have to grep CloudWatch. Latency and time-to-first-page percentiles, error and degraded rates,
cost per answer (cache-adjusted — most input tokens are prompt-cache hits, so naive token counting
overstates spend several-fold), traffic and thumbs-up rate, two SLOs with error-budget burn, marts
freshness, red-team pass rates by attack class, the deploy timeline, and infra saturation.

Every reading comes from Postgres, so the deck stays up when Logfire or the AWS APIs don't. It reads one
pre-aggregated `app.ops_rollup` row per window rather than scanning the audit trail on each poll; a cold or
stale rollup fills in behind you (or press **refresh** to wait for it). Panels with no rows yet read
"no data" — they light up as you run things:

```bash
make loadtest          # k6 -> app.load_tests            (needs k6 installed)
make redteam           # promptfoo -> app.security_runs   (costs model tokens)
make injection-suite   # the deterministic guard tests    (free; also runs in CI)
make ops-rollup        # recompute the deck's windows now
make rollback          # revert App Runner to the previous image (prod)
```

See [`docs/runbook.md`](./docs/runbook.md) for what to do when a lamp goes red, and
[`SECURITY.md`](./SECURITY.md) for the threat model the red-team exercises.

## Job queue (optional, local experiment)

A Redis Streams queue can sit in front of the data agent, built to run a controlled worker-scaling
experiment (s40–s42) rather than to ship to prod — `QUEUE_MODE` defaults to **off**, so a plain `make up`
is unaffected. Turn it on with:

```bash
make queue-up              # QUEUE_MODE=on, brings up redis + N agent-worker replicas + Grafana/Prometheus
make queue-up WORKERS=3    # scale the consumer-group replicas
```

Grafana (<http://localhost:3000>, anonymous admin, local-only by design) ships a pre-provisioned queue
dashboard; Prometheus (<http://localhost:9090>) is scraped from `backend-api`, every `agent-worker` replica
(DNS-discovered), and `ops/stats_exporter.py` — a ~100-line stdlib per-container CPU/mem exporter that
replaced cAdvisor (cAdvisor can't name containers on Docker Desktop). `make down` tears down the `queue`
and `obs` profiles along with everything else.

Chat jobs are at-least-once over `agent:jobs`: a worker publishes its result before acking so the stream
length stays an honest admission depth, backend-api is the single writer of `query_runs` and only then sets
a per-job cancel key, workers heartbeat by self-reclaiming their own pending entry every ~2s so the 30s dead-
worker reaper only ever redelivers real failures, and a job that keeps failing dead-letters after
`MAX_DELIVERIES` (3). The chat UI shows `Queued — position N…` while a job waits for a worker slot and
`Worker restarted — rebuilding the answer…` if a dead worker's job was picked up by a survivor.

- `make c-run [QUEUE=on|off] [WORKERS=N] [USERS=N] [STUB=N]` — one load cell end-to-end (direct vs. queued).
- `python3 scripts/wsweep.py` — the full s41 worker-count × stub-latency sweep; receipts land in `out/wsweep/`.
- `./scripts/chaos.sh kill-worker|poison-job|flood|dlq` — chaos drills against a `queue-up` stack.
- Write-ups: `.lavish/s40_queue-experiment-plan.html`, `s41_worker-scaling-experiment.html`,
  `s42_worker-scaling-results.html`. See `AGENTS.md` → "Job queue: Redis Streams in front of the data agent
  (s40–s42)" for the full design (at-least-once semantics, the redis-py 8.x timeout quirk, why
  `AGENT_HOST_PORT` stays published, and the queue telemetry on `query_runs`).

## Golden Examples (the eval loop)

Admins also get a **Golden Examples** tab for authoring *golden answers* — the 100/100 benchmarks the eval
loop scores the agent against — as a plain table of a golden's question, ① SQL extract, filter, and grader
spec. (The live object-preview, the page-column drag/arrange report editor, and the Structured
Object Builder were removed along with the in-browser chart stack — see "Answers are Google Slides decks"
in `AGENTS.md`.) The filter renders as dimension chips (`BuilderFilter.tsx`, typed vocabulary derived from
the SQL extract's `FROM` table) ANDed on top of the base extract's own preserved `WHERE`, with a raw-SQL
escape hatch for anything the chips can't express. A **◆ GRADER** panel (`GraderEditor.tsx`/`graderSpec.ts`)
turns the golden's `grader` jsonb into grain-driven dropdowns and gates draft → ready promotion with the
same checks CI's pack-lint runs. Goldens live on `app.eval_cases` (CRUD under `/admin/eval-goldens`), and
the dataset picker covers all three governed datasets (`nsw_sales`, `nsw_rent`, `nsw_yield`). Deterministic
graders (`services/data-agent/agent/eval_graders.py`) compare a run's extracted values and manifest-derived
KPI/table figures against a `ready` golden; every `/ask` is stamped with an `agent_versions` build
fingerprint (provider + model + prompt/skills/knowledge hashes, `GET /agent/version`).

Goldens are version-controlled: `make eval-export` serialises `app.eval_cases` to `evals/cases/*.yaml` (the
repo is the source of truth, the DB a working surface), redacting anything promoted from a real prod answer
— remapped user, size-capped rows — and `make eval-import` seeds any environment from the pack. `make eval`
(down to a single `CASE=`) scores the pack against the running agent, including an LLM-as-judge that labels
answer quality (`low`/`medium`/`high`) and must reproduce the golden set's own labels (calibration) before
its verdicts count — see "Label judge + calibration + G5" in `AGENTS.md` for the full rubric and gating
rules. Every golden carries a question tier (`T1`–`T7`, the
coverage ladder documented in `AGENTS.md`), and `draft` goldens — agent-drafted first passes not yet curated
to `ready` — are skipped by `make eval` unless `INCLUDE_DRAFTS=1` is passed, so an un-curated question is
never scored against empty ground truth. `make eval-compare A=<run> B=<run>` is the regression
gate: it blocks on **any** case flipping pass → fail, not on the headline average moving, and CI runs a
free, zero-LLM-cost lint of the pack itself on every merge (`tests/test_eval_pack.py`). `make eval-diagnose`
reads a scored run's traces and proposes one-lever hypotheses — read-only, it never writes a fix. An
admin-only, read-only **Evaluations** tab shows base-vs-experiment runs, the gate verdict, and per-case
scores linked back to their `query_runs` trace. Batch scores land in `eval_runs`/`eval_results`; real
improvement cycles run against this loop are written up in `docs/evals/cycle-001.md`–`cycle-003.md`.

A chat answer can skip straight to a draft golden: admins see a **"★ save as golden"** chip on any answered
chat result, which copies the already-captured question/SQL into a new draft (no agent re-run) and opens it
in the editor. The base extract's own `WHERE` is always preserved verbatim; the filter chips' predicate only
ANDs a further condition on top. Ordinal columns like `area_band` and `bedroom_band` render in their natural
order rather than alphabetically; curators tweak the order per dataset from a data-knowledge panel in the
Sandbox tab (backed by `app.dataset_ordinals`).

## Authentication (dev stub → Google Sign-in)

Auth runs in one of two modes, chosen at runtime — the frontend reads `GET /auth/config` and adapts, so
**flipping to real auth needs no rebuild**:

- **`dev` (default)** — a local dev-auth stub. The login screen shows the three seeded users; the backend
  mints a signed HS256 token and also sets it as an httpOnly `dp_session` cookie, so a page reload keeps the
  session (the frontend calls `resumeSession()` on mount) instead of dropping it back to the login screen.
  `POST /auth/logout` clears the cookie. Everything runs offline.
- **`google`** — real **Google Sign-in** (OIDC). The frontend renders the official Google Identity Services
  button, which hands back a Google-signed RS256 ID token; the backend validates it against Google's public
  **JWKS** (no client secret needed), then **just-in-time provisions** the user into `app.users` keyed by
  their Google `sub`, so RLS and the admin role stay driven by our own database. Emails listed in
  `ADMIN_EMAILS` map to the admin role; everyone else is a `user`.

To switch, set `AUTH_MODE=google`, `GOOGLE_CLIENT_ID`, and `ADMIN_EMAILS` in `.env` (see `.env.example`),
then restart backend-api. The OAuth client must be a **Web** client with the frontend origin
(http://localhost:5230 locally) as an authorized JavaScript origin; until then, `dev` mode is the working
local experience.

The `/me` endpoint returns the current user's profile in both modes.

## Using the real LLM agent instead of the offline stub

The agent answers **offline by default** via a deterministic NL→SQL stub, so the demo runs with no API key.
To use the real agent, put a provider key in `.env` (see `.env.example`) and rebuild data-agent — `make up`
already installs the data-agent's `llm` extra. The provider sits behind an abstraction (Decision G), selected
by `LLM_PROVIDER`:

- **`deepseek` (default)** — set `DEEPSEEK_API_KEY`.
- **`anthropic`** — set `LLM_PROVIDER=anthropic` and `ANTHROPIC_API_KEY`.

With a real provider, the agent also gets per-user memory: it recalls relevant past preferences (pgvector
cosine search over `app.user_memories`, RLS-scoped — a user's memory is isolated like their data) at the
start of every question, and calls `remember` when you state an explicit preference (e.g. "I only care about
units, not houses").

New conversations also get a short (3–5 word) sidebar title summarising the first question, generated by a
small title agent kept isolated on the data-agent (`POST /agent/title`) and called from a background task —
so titling never adds latency to the answer and can never break it. Without a provider key it falls back to
an offline heuristic. Retitle pre-existing conversations with
`docker compose exec backend-api python -m app.backfill_titles` (`--all` / `--dry-run`).

Every agent run is traced with the **Logfire SDK** (an OpenTelemetry SDK) — tool calls, model requests, and
(with `capture_all=True`) the raw HTTP payloads sent to the provider. Spans land in the **central MLflow**
server run by `../nmp-central-ai` (`make platform-up`; this stack runs no MLflow of its own): `make up` exports
them to `OTLP_ENDPOINT=http://mlflow:5000` over the external `nmp-central` docker network, tagged with
`MLFLOW_TRACE_EXPERIMENT_ID` (the `data-qa/evals` experiment, so eval runs and their agent traces sit
together — the id comes from `make -C ../nmp-central-ai mlflow-init` → `.mlflow-ids.env`, copied into `.env`;
there is no default), so http://localhost:5000 shows span waterfalls, token/cost aggregates, eval runs
and the `data-qa-agent` registry (@champion/@challenger) in one UI — no external account needed. Set
`LOGFIRE_TOKEN` to *also* ship to Logfire Cloud; exporters are additive.

### Template packs (the deck's design)

The Slides deck the agent produces is built from a **template pack** — two Google files a curator edits by
hand, plus a synced snapshot in the repo:

| Piece | Where | Who edits |
|---|---|---|
| `Pack.slides` | Drive: `Data Pilot/packs/<name>-v<n>/` | curator, in Google Slides — one *library slide* per layout; a shape's **alt-text title** (`headline`, `chart`, `commentary`, …) is what makes it a slot |
| `Pack.sheet` | same folder | curator, in Google Sheets — the `_pack` catalogue tab (which layouts exist and when to use each) plus `tpl_*` tabs whose hand-styled charts the builder clones |
| `packs/<name>/pack.json` | this repo | `scripts/pack_sync.py` only — the snapshot the runtime reads; never edit it by hand |

```bash
make pack-scaffold    # create both Google files, write the two ids into .env, then sync
make pack-sync        # re-read a curator's edits into packs/<name>/pack.json
make pack-sync ARGS=--check   # CI-friendly: non-zero if pack.json is stale
```

`PACK_NAME` (default `nsw-property`) picks the pack; `PACK_DIR` says where the snapshots live (the container
gets `./packs` mounted read-only). With no pack.json — or with `GOOGLE_SHEET_TEMPLATE_ID` unset — the agent
falls back to the built-in catalogue and builds slides from predefined Slides layouts exactly as before.

Each run then gets one Sheet with `Data` (a named Sheets **Table** per slide, typed from `units.py`, with the
slide's chart anchored beside it), `Manifest` (one row per slide: layout, table, range, chart id, query, mart,
slide link) and `README` tabs — and a deck whose last slide is an auto-appended **Sources & SQL** listing every
query the answer rests on.

## Troubleshooting

- **`central Postgres down`** — `make up` preflights `localhost:5432`; run `make platform-up`. This stack
  has no database container of its own (platform M3). If 5230/8000/8100 clash, change the left-hand side of
  the `ports:` mapping in `docker-compose.yml`.
- **Empty marts / no data** — the `pipeline` job builds the marts from `propertyiq_staging.*`. If those are
  empty, run `propertyiq-getdata db update` in `../propertyiq_getdata` first; then `make pipeline`, or
  `make reset` then `make up` for a clean slate (drops this project's schemas in `dataqa` so migrations +
  pipeline re-run; the database itself stays).
- **Frontend can't reach the API** — CORS allows `http://localhost:5230`; if you change the frontend port,
  add the new origin to `EXTRA_CORS_ORIGINS` in `.env` (comma-separated) rather than editing
  `cors_origins` in `services/backend-api/app/config.py`.
- **Traces 403 against MLflow** — its DNS-rebinding guard only accepts known `Host` headers; in-network span
  export arrives as `mlflow:5000`, which `docker-compose.yml` already allowlists via
  `MLFLOW_SERVER_ALLOWED_HOSTS`. If you front MLflow with a different hostname, add it to that list too.

## Deploy to AWS (live)

The live site is the **walk-in demo with no database** (s52), deployed with Terraform under
[`infra/terraform/demo/`](./infra/terraform/README.md): one App Runner service runs backend-api with
`DEMO_MODE=1 DB_DISABLED=1`, and the frontend is a static Vite build in S3 behind CloudFront. Chat replays
the recorded pack baked into the image; the Goldens / Evals / Ops / Architecture / Admin tabs read a static
JSON dump committed at `frontend/public/exhibits/` (refresh it with `make export-exhibits` against the local
stack); the SQL editor and Explore are dev-only. No VPC, no Aurora, no Secrets Manager — about $5/month, no
cold start. Merging to `main` is the push-button deploy — `.github/workflows/deploy-aws.yml` builds/pushes
the image, applies Terraform, starts the App Runner deployment, deploys the frontend, and smoke-tests the
live URL (`scripts/cloud_smoke.sh`) in about five minutes; auth is GitHub OIDC, no stored keys. CloudWatch
5xx and billing alarms → SNS email ship with it. Everything below that needs Postgres (the eval loop, the
SQL editor, Explore, RLS, daily AI caps) is the local `make up` stack. The earlier Aurora-backed stack
(s12–s51: App Runner + ECS jobs + Aurora Serverless v2 + Secrets Manager) is retired; see
`infra/terraform/README.md` for the cutover runbook. The Azure Bicep scaffold under
[`infra/`](./infra/README.md) stays as a reference and is not deployed.

### Daily AI usage caps

In the cloud, each user gets a daily budget of LLM-backed calls — `/ask`, `/ask/stream`, and the SQL
editor's AI assist share one counter (resets midnight UTC; exceeding it returns **429**): free **5/day**,
paid (plan `plus`/`pro`) **10/day**, admins uncapped. `ASK_DAILY_LIMIT_FREE` / `ASK_DAILY_LIMIT_PAID`
tune the limits (0 = off); the local compose stack sets both to 0 so repeated `make smoke` runs never 429.

## Tooling & conventions

- **Package manager:** `uv` · **Lint/format:** Ruff · **Types:** mypy (strict) · **Tests:** pytest + smoke
- **Secrets:** `.env` (never committed) locally; AWS Secrets Manager in the cloud. See `AGENTS.md` for the
  full conventions.
