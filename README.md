# Superset Integration Service

Programmatic access to Apache Superset charts via REST API — dynamic filtering, TTL-cached auth, and embed research.

## What it does

- Authenticates with Superset and caches the token (TTL: 10h)
- Fetches chart `query_context` and mutates it at runtime (filters, time range)
- Posts modified context to `/api/v1/chart/data` to retrieve data
- Research on embedding charts via iframe + Guest Token

## Stack

Python · httpx · cachetools · React · pandas · Docker · MySQL

## Services

**SupersetAuth** — login + TTL cache
```text
POST /api/v1/security/login  →  cache token (10h)

**CalllogReportService** — dynamic chart query

text
GET  /api/v1/chart/{id}       →  extract query_context
POST /api/v1/chart/data       →  inject filters + time range → return data

## Key concept

Superset stores each chart's query as `query_context`.
Instead of writing new queries, you fetch, mutate, and replay it.

python
# Inject client filter
q0["filters"].append({"col": "cd_clientId", "op": "IN", "val": client_ids})

# Update time range
qc["form_data"]["time_range"] = date_range

## Embed options

| Method | Notes |
|---|---|
| iframe + Guest Token | `EMBEDDED_SUPERSET` feature flag required |
| Embed SDK | React wrapper, handles token refresh |

## Environment Variables

| Variable | Description |
|---|---|
| `SUPERSET_BASE_URL` | Base URL of your Superset instance |
| `SUPERSET_USERNAME` | Login username |
| `SUPERSET_PASSWORD` | Login password |
| `SUPERSET_PROVIDER` | Auth provider (default: `db`) |


Save this as `README.md` in your repo root and GitHub will render it automatically.
