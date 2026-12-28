# Bounded Agent Runtime

[![CI - verify](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/workflows/verify.yml/badge.svg)](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/workflows/verify.yml)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Hiring manager quick scan

**Role fit:** Python Backend · FastAPI · API/Integration · AI Application Engineering

**What to notice:** this is not a prompt demo. It is a PostgreSQL-backed runtime built around explicit state, authorization, approvals, worker fencing, uncertain external outcomes and recovery.

- **Python / FastAPI / Pydantic / PostgreSQL**
- **261 passing tests** and **90.01% coverage** in the preserved v2 evidence archive
- Real process-death, concurrency, tenant-isolation and PostgreSQL interruption tests
- Persistent approvals and bounded reconciliation instead of blind retries
- CI covers typing, migrations, security checks, Docker smoke, evals and recovery drills

**Fastest review path:** [architecture](docs/architecture.md) → [process-death tests](tests/failure_injection/test_process_death.py) → [tenant security](tests/security/test_tenants.py) → [recovery drill](scripts/recovery_drill.py)


A Python/FastAPI agent runtime with PostgreSQL state, tenant authorization, persistent
human approvals and recovery for uncertain external effects.

When a tool succeeds and its worker dies before recording the result, blind retry can
repeat the effect. This runtime commits dispatch intent before HTTP, fences database
updates with leases, and resolves uncertainty through bounded, read-only reconciliation.

**Verified scope:** an executable engineering reference with PostgreSQL concurrency,
process-death, isolation, failure and security tests. Default decisions/effects are
synthetic. The GitHub Issues adapter has deterministic contract tests; live authenticated
provider writes and live model quality remain unverified. No production users, uptime,
customer scale, professional title or universal exactly-once guarantee is claimed.

## Review the evidence

| Engineering question | Executable evidence |
|---|---|
| External success outlives the worker | [Process death](tests/failure_injection/test_process_death.py), [partial commits](tests/failure_injection/test_recovery.py) |
| Competing or stale workers | [PostgreSQL ownership races](tests/concurrency/test_ownership.py) |
| Cross-tenant access or approval replay | [Tenant security tests](tests/security/test_tenants.py), [tenant model](docs/tenant-model.md) |
| Provider commits before timeout | [GitHub runtime recovery](tests/integration/test_github_runtime.py), [native contracts](tests/contract/test_github_provider.py) |
| Target changes after approval | [Provider binding regression](tests/security/test_provider_binding.py) |
| Recovery consumes budget or races operators | [Budget exhaustion and manual lookup](https://github.com/naraya07pedro-spec/agent-runtime-python/blob/5344a7582b589e236df3dcf47f182d385137bb4d/tests/failure_injection/test_reconciliation_lifecycle.py#L32-L54): four automated requests perform only two lookups, enter MANUAL_REVIEW, and a separate manual lookup does not replay the effect. [Abandonment and late completion](https://github.com/naraya07pedro-spec/agent-runtime-python/blob/5344a7582b589e236df3dcf47f182d385137bb4d/tests/failure_injection/test_reconciliation_lifecycle.py#L122-L146): the dispatched action stays recorded, outcome remains effect_unknown, and a stale completion is rejected. Both paths use synthetic effects and passed [26 Dec PostgreSQL verification](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/runs/51925160598/job/160541393346). |
| Shutdown, overload and poison jobs | [Real SIGTERM](tests/failure_injection/test_sigterm.py), [admission contention](tests/concurrency/test_admission_bounds.py) |
| Database interruption and restore | [Connection death](tests/failure_injection/test_database_interruptions.py), [SIGKILL/restore drill](scripts/recovery_drill.py) |
| Oversized, misleading or fragmented HTTP bodies | [Ingress pre-buffer regression tests](tests/security/test_ingress_prebuffer.py): oversized declarations are rejected before reading; actual chunks are checked before buffering even with a false small header; exact-limit and tiny/empty fragments preserve the input. This is a local ASGI middleware boundary, not distributed DDoS protection. |
| What passed at a known revision | [22 Dec 2026 verification](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/runs/51116403136) at [916f2ab](https://github.com/naraya07pedro-spec/agent-runtime-python/commit/916f2ab6e6177d53faf432384f06eef11fe520b5): verify and container-smoke passed. For newer revisions, inspect [current CI runs](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/workflows/verify.yml). |

[Evidence inventory and 18-gap plan](docs/hardening-v2-plan.md) record source provenance,
exclusions and sanitization. New fixtures preserve observed failure mechanisms and are
explicitly synthetic; private workflow/customer data is not copied. Committed
[earlier reports](artifacts/test-summary.md) retain their original v1 SHA/date. Use current
CI artifacts for later revisions; test counts are not counts of unique failure scenarios.
The [v2 archive](evidence/v2/README.md) preserves its tested SHA, 261 passing tests,
90.01% coverage and actual interruption/restore drill results.

### One-minute worker failure review

- [External success before worker exit (assertions)](https://github.com/naraya07pedro-spec/agent-runtime-python/blob/5ec8203302a75020f013626d38e6611aa987f2d6/tests/failure_injection/test_process_death.py#L71-L81): the child exits with code 73, the effect count is one while the execution is still TOOL_EXECUTING, and after lease expiry, recovery and reconciliation the execution returns to CREATED with the effect count still one.
- [Worker exit after claim (assertions)](https://github.com/naraya07pedro-spec/agent-runtime-python/blob/5ec8203302a75020f013626d38e6611aa987f2d6/tests/failure_injection/test_process_death.py#L108-L125): the replacement receives a new lease token, a stale finish is rejected, and the recovered execution succeeds without an external effect.
- [Exact verification run 51720976715](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/runs/51720976715) passed verify and container-smoke at the linked revision. Both examples use local PostgreSQL and synthetic provider effects; neither establishes universal exactly-once delivery.

## Architecture

PostgreSQL owns execution identity, the work queue, approvals, recovery budgets and
transactional events. Workers take short row locks, release them before I/O, and recheck
lease token/owner/tenant/expiry before completion. A separate reconciliation ledger tracks
AMBIGUOUS, RECONCILING, MANUAL_REVIEW, RESOLVED and ABANDONED. Unknown or absent provider
results never permit another write. Abandonment records `effect_unknown`, not cancellation.

Tenant identity comes from server-bound credentials. Model output cannot choose tenant,
repository, URL, authority, approval or retry safety. Per-tenant admission capacity and
quotas are shared through PostgreSQL. API/worker process metrics are exported separately;
DB metrics represent durable facts across workers. No mandatory broker or agent framework.

Read [architecture](docs/architecture.md), [recovery semantics](docs/reliability-model.md),
[reconciliation](docs/reconciliation.md), [provider contract](docs/provider-contract.md)
and [limitations](docs/limitations.md).

## Architecture diagram

```mermaid
flowchart LR
    C[Client request] --> API[FastAPI API]
    API --> AUTH[Tenant auth and admission bounds]
    AUTH --> Q[PostgreSQL queue with dispatch intent]
    Q --> W[Worker acquires lease]
    W --> APPR{Approval required}
    APPR|"pending or denied"| W
    APPR|approved| T[External tool call]
    T --> OUT{Outcome}
    OUT|certain| CMT[Fenced write commits result]
    OUT|ambiguous| REC[Bounded read-only reconciliation]
    REC|resolved| CMT
    REC|unresolved| MAN[Manual review]
    CMT --> DB[(PostgreSQL)]
```

## Run the sandbox

Requires Python 3.12+ and Docker Compose.

```bash
git clone https://github.com/naraya07pedro-spec/agent-runtime-python.git
cd agent-runtime-python
python3 scripts/bootstrap.py
docker compose up --build -d --wait
python3 scripts/smoke.py
```

Bootstrap creates random local keys only when `.env` does not exist; existing configuration
is left unread and unchanged. Compose runs PostgreSQL, migrations, an API, worker and
independently committed sandbox provider. Only API port 8000 is published on loopback.
Sandbox notifications/refunds send no messages or money. OpenAPI: `http://localhost:8000/docs`.
API, approval and operator credentials have distinct authority. See the [runbook](docs/runbook.md).

For Python development: `uv sync --locked`; configure PostgreSQL and the sandbox through
injected environment or local configuration, run `uv run alembic upgrade head`, then
`uv run uvicorn app.api:create_app --factory --no-access-log` and
`uv run python -m app.worker`. Use disposable databases for all tests.

## Provider and security boundaries

| Tool | Effect | Approval |
|---|---|---|
| lookup_customer | Sandbox read | No |
| upsert_ticket | Sandbox idempotent write | No |
| send_notification / refund_payment | Sandbox irreversible append | Yes |
| create_issue | Non-idempotent GitHub issue in a bound repository | Yes |

The fake model recognizes `lookup customer demo`, `create ticket demo` and
`notify customer demo`. The optional OpenAI Responses adapter uses native function calls
with independent validation and bounded I/O. Configure credentials outside chat; no paid
provider call is part of normal CI. [Optional live GitHub check](provider_checks/test_github_live.py)
requires a separate disposable-repository opt-in and otherwise skips.

## Reproduce one worker-crash failure

From a fresh checkout, install Python 3.12+ and uv. Provision a new disposable
PostgreSQL database whose name ends in `_test`, then set `TEST_DATABASE_URL` to its
`postgresql+asyncpg://` connection URL. Tests migrate and truncate that database;
never reuse a shared or production database. With that isolated database configured:

```bash
uv sync --locked
REQUIRE_POSTGRES_TESTS=1 uv run --locked pytest -q tests/failure_injection/test_process_death.py::test_real_process_exit_after_external_success
```

[The test](tests/failure_injection/test_process_death.py#L14-L80) starts a loopback
sandbox and a separate worker process. It asserts exit code 73 after one committed
synthetic notification, observes `TOOL_EXECUTING`, expires the lease, then recovers and
reconciles to `CREATED`. The effect count must remain one. The database requirement
above prevents a misleading skipped result when PostgreSQL is absent.

[25 Dec 2026 verification job](https://github.com/naraya07pedro-spec/agent-runtime-python/actions/runs/51720976715/job/159887349833)
records both process-death tests passing within the 279-test PostgreSQL suite at
[revision 5ec8203](https://github.com/naraya07pedro-spec/agent-runtime-python/commit/5ec8203302a75020f013626d38e6611aa987f2d6).
This is source and CI evidence for a synthetic recovery scenario; the isolated command
above is a reviewer reproduction path, not a separate recorded run or a claim about
real provider delivery.

## Verify and operate

```bash
uv sync --locked
make lint
# TEST_DATABASE_URL must name a disposable *_test database; tests truncate it.
REQUIRE_POSTGRES_TESTS=1 uv run pytest --cov=app
make eval
make benchmark
```

CI checks the exact PR head with Ruff, strict mypy, PostgreSQL tests, deterministic evals,
87% minimum combined statement/branch coverage, migration roundtrip/drift/populated upgrade,
tracked credential patterns, dependency audit, Docker build/TCP smoke, worker metrics and
actual PostgreSQL SIGKILL/restore. The optional live provider result is separate from the
normal test count. Benchmark artifacts measure CI-runner admission only, not production capacity.

[Backup/restore](docs/backup-restore.md) requires read-only recovery mode and review of
post-snapshot external effects before workers resume. [Threat model](docs/threat-model.md),
[operability](docs/observability.md), [ADRs](docs/adr/README.md),
[red-team findings](docs/review-gates.md) and [interview notes](docs/interview-notes.md)
explain both verified behavior and unresolved boundaries.

MIT licensed. Claims describe the artifact and measured tests, not production history.
