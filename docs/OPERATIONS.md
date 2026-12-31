# Custos operations guide

How to run, configure and check Custos. Start with the [README](../README.md) for what it is and why.

## Configuration

All limits are configurable via environment variables, adjustable without a rebuild.

| Variable | Default | Purpose |
|----------|---------|---------|
| `CUSTOS_DAILY_CAP` | 150 | Daily query cap (spike/abuse protection) |
| `CUSTOS_MONTHLY_CAP` | 4000 | Monthly query cap (budget protection, the real control) |
| `CUSTOS_SESSION_QUOTA` | 25 | Per-session query limit. Not a cost control (the caps are). Prevents one visitor from consuming the whole day. At 150/day, 25 is roughly a sixth. |
| `CUSTOS_RATE_PER_MIN` | 8 | Per-IP requests per minute |
| `CUSTOS_MAX_QUERY_LEN` | 500 | Maximum query length in characters |
| `CUSTOS_CONTACT_LINE` | (unset) | Contact line appended to the session-quota message, e.g. "get in touch at andrew@example.com for a full walkthrough". Unset = no contact line. |
| `CUSTOS_ADMIN_TOKEN` | (required) | Bearer token for the admin status endpoint |
| `CUSTOS_CORS_ORIGINS` | localhost dev origins | Comma-separated allowed CORS origins |
| `CUSTOS_TRUST_PROXY` | off | Trust X-Forwarded-For (set to 1 behind Caddy in production) |
| `CUSTOS_LLM_PROVIDER` | anthropic | LLM backend: `anthropic` (calls `api.anthropic.com` directly) or `bedrock` (calls Amazon Bedrock, no API key, see `deploy/PREREQUISITES.md`). |
| `CUSTOS_MODEL` | claude-sonnet-4-6 | Anthropic model ID. Only read when `CUSTOS_LLM_PROVIDER=anthropic`. |
| `ANTHROPIC_API_KEY` | (required) | Anthropic API key. Read from environment only, never in the repo. Required when `CUSTOS_LLM_PROVIDER=anthropic`, the default; not read at all in `bedrock` mode. |
| `CUSTOS_BEDROCK_REGION` | `AWS_REGION`, else `us-east-1` | AWS region for the Bedrock inference endpoint. Only read when `CUSTOS_LLM_PROVIDER=bedrock`. |
| `CUSTOS_VECTOR_BACKEND` | qdrant | Vector store backend: `qdrant` or `pgvector`. See ADR-001 (`docs/decisions/001-vector-store.md`). |
| `CUSTOS_PGVECTOR_DSN` | (required when backend is pgvector) | Postgres connection string, e.g. `postgresql://user:password@host:5432/custos`. Apply schema first with `make migrate-pgvector`. |
| `CUSTOS_AGENT_RUNTIME` | native | Agent loop implementation: `native` (hand-rolled) or `langgraph` (`langgraph.graph.StateGraph`). See the ADR (`docs/decisions/006-agent-runtime.md`). |

## Secret scanning

**CI (the real control):** GitHub Actions runs `gitleaks detect` on every push and PR. This is the actual enforcement; it blocks merges on any finding regardless of what is installed locally.

**Pre-commit hook (convenience):** A local hook runs `gitleaks protect --staged` on each commit. It lives in `.git/hooks/` and is neither cloned nor shared. To install locally:

```bash
brew install gitleaks    # one-time
# The hook is already at .git/hooks/pre-commit
```

The `.gitleaks.toml` config allowlists the corpus directory only (synthetic PII using reserved ranges). The scanner stays live on application code, tests, and evals.

## CI

GitHub Actions runs on every push:
- **Secret scan** (`gitleaks detect`): blocks on any finding
- **Lint**: ruff, mypy --strict
- **Backend**: pytest, deterministic evals, matrixed over both vector store backends (Qdrant, pgvector)
- **Frontend**: tsc type check, vitest, production build

LLM-dependent evals (`make evals-full`) are not run in CI. They require an API key and cost ~$0.50 per run. They are run manually before releases.

## UI build

The frontend reads the API origin from `VITE_API_URL` at build time:

```bash
VITE_API_URL=https://api.your-domain.com npm run build
```

## Embed policy

The UI serves a `Content-Security-Policy: frame-ancestors` header that restricts which sites can embed the demo in an iframe. This is deliberately restrictive: without it, any site can iframe the demo and burn the daily API budget under their own branding. The allowlist is in `ui/public/_headers`.

Default (unset): `http://127.0.0.1:8000` (local dev).

## Demo corpus

A byte-reproducible set of documents for **Meridian Home Services**, a fictional HVAC/plumbing/electrical company. Pinned seed and reference date produce identical output on every run. Includes:

- General-access docs (handbook, SOPs, FAQ, pricing)
- Restricted docs (HR records with synthetic PII, financial memo)
- Injection payloads seeded in normal-looking documents (for red-team evals)

All PII is synthetic and uses reserved/invalid ranges. See `corpus/output/manifest.yaml`.

## Proof-of-value demo kit

A separate kit for showing this to a prospective buyer: a 16-document
corpus for a second fictional company with three access personas, a
one-command `make demo` bring-up (measured well under three minutes), a
30-minute demo script, and a security questionnaire answered against this
repository's actual code. Start at [demo/README.md](../demo/README.md).

## Honesty rule

Custos never claims to do something it only simulates. If a tool call is stubbed, the UI and the response say "(simulated)". No fake bookings, no fake emails, no fake calendar checks.
