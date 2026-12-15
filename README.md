# Metriqen

**Local LLM serving gateway and performance engineering**  
Go · Python · FastAPI · Ollama

Metriqen explores the engineering between an LLM runtime and an application: bounded admission, OpenAI-compatible streaming, cancellation, operational controls and repeatable performance measurement. It is a local research prototype, not a new inference kernel or a production SaaS.

[![CI](https://github.com/naim-munshi/metriqen-llm-serving-optimization/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/naim-munshi/metriqen-llm-serving-optimization/actions/workflows/ci.yml)
[MIT License](LICENSE) · [Case study](docs/PORTFOLIO_CASE_STUDY.md) · [Quickstart](#quickstart--local-inference) · [Benchmark evidence](docs/benchmarks/experiments/2026-10-20-ollama-parallelism-abab.md)

## Engineering at a glance

| Component | Engineering contribution |
| --- | --- |
| Go gateway | JSON/SSE inference API, bounded admission, cancellation and error handling |
| Local model runtime | Ollama integration, optional model lifecycle controls |
| Control plane | FastAPI with optional local authorization and operations features |
| Evaluation | Repeatable concurrency studies, latency/throughput and separate quality checks |

**What the experiments show:** serving changes can improve one workload while hurting another. Historical parallelism and FIFO experiments found workload-dependent trade-offs; they do not establish a causal speedup from Metriqen. Results retain their original experimental conditions and dates.

**Status (reviewed December 15, 2026):** local prototype; portfolio v1.0 has not been released. [October 31 main CI](https://github.com/naim-munshi/metriqen-llm-serving-optimization/actions/runs/41190048685) passed on the current main source at the time of this review. Source CI is not independent Mac hardware, browser, production security or performance acceptance.

[System architecture](#system-architecture) · [Offline demo](#one-command-offline-portfolio-demo) · [Release evidence and limitations](docs/PORTFOLIO_CURRENT_STATUS.md)

## Detailed engineering record and acceptance gates

<details>
<summary>Historical release decision, local runtime blockers and acceptance checklist</summary>

## Current release decision — October 31, 2026

**Portfolio v1.0 is not released yet: NO-GO pending owner evidence.**
**Current source milestone (October 31, 2026):** [PR #173](https://github.com/naim-munshi/metriqen-llm-serving-optimization/pull/173), merged as [`c14b1fb`](https://github.com/naim-munshi/metriqen-llm-serving-optimization/commit/c14b1fb07a33922aae631a449ebcd287c914d3a1), after **13/13 green final PR-head CI jobs**; the same 13/13 checks passed on that exact post-merge `main` SHA. Source CI **cannot certify a Mac run**, hardware acceleration, actual TTFT/p95 or production tenant isolation.

**What was actually observed on the operator's Mac:** pinned `llama3.2:1b` native/Go JSON+SSE, real 11-check model lifecycle and rollback, P5 true Ollama outage/recovery with resumed inference, real client SSE-cancellation/admission-slot release and one recovered JSON completion (operator terminal PASS, private report not independently inspected); authentic Safari Responsive Design Mode **390×844** first-screen screenshots of Operations and Model Manager. These are **not** full mobile/keyboard/media, production-security or benchmark signoffs.

**The latest P2 Mac preflight remains BLOCKED:** the machine was on **Battery Power**, Ollama server reported `0.40.11` while the CLI earlier warned of client `0.30.8`, the actual `OLLAMA_NUM_PARALLEL` configuration was not confirmed, and live `n_slots` remained unverified. **Do not start or fabricate a P2/P3 experiment on these conditions.** No local process or approved model should be restarted by a GitHub action.

**Fast next action (safe, read-only):**
```bash
python3 -m tools.benchmark.mac_runtime_diagnostic
```
This prints a sanitized blocker report, **not benchmark approval**.
[Owner-specific Mac unblock protocol](docs/operations/mac-benchmark-blocker.md) · [Only remaining Mac/owner steps](docs/operations/mac-only-remaining-acceptance.md) · [Six independent P1–P6 acceptance gates](docs/PORTFOLIO_V1_ACCEPTANCE.md) · [Evidence tracker #81](https://github.com/naim-munshi/metriqen-llm-serving-optimization/issues/81)

**Still required before any `v1.0.0` tag:** new AC/slots/thermal-controlled real P2 A1/B1/A2/B2; a Metriqen-owned P3 1 KiB vs 4 KiB SSE before/after with separate quality and honest negative-result reporting; genuine Safari 320px, complete keyboard/VoiceOver and owner-redacted public media; any explicitly advertised tenant/security acceptance; actual GitHub administrator-enforced `main` branch rules, final evidence review and explicit approval. Main remained **unprotected** in the latest inspection. [Branch protection guide](docs/operations/repository-branch-hygiene.md).

The historical [October 27 release closeout](docs/operations/v1-final-closeout.md) and [October 14 development status](docs/PROJECT_STATUS.md) are dated snapshots, not today's evidence. See the [real Mac handoff](docs/operations/portfolio-final-mac-handoff.md). For safe existing-local-service checks only, use the [readonly reviewer preflight](docs/operations/local-readonly-review-preflight.md); its synthetic CI and real local health checks cannot approve P4/P5.

**Scope boundary:** optional v2 public HTTPS, Google OAuth login and actual GPU autoscaling remain separate roadmap work. The reviewed v1 does not advertise those as production-ready. Third-party Ollama models, datasets and dependencies retain their own license terms; the repository's MIT does not relicense weights.

</details>

## At a glance

| Area | Implemented today | Boundary |
| --- | --- | --- |
| **Serving** | Go `/v1/chat/completions` gateway, streaming SSE/nonstream JSON, bounded validation, cancellation and sanitized errors | Local upstream only; legacy developer mode may be **unguarded**; optional JWT/project checks are **not** production identity |
| **Admission control** | Four local active slots, opt-in FIFO waiting queue, Redis-backed project request quotas and in-flight leases, conservative output-cap reservations | Project guards must be explicitly enabled on all replicas; no continuous batching or GPU token-level scheduling |
| **Model management** | Operator-only local Ollama registry, digest approvals, preload/unload, named deployments/rollback; opt-in SQL deployment-ready project routing | Approval in operator UI does not itself block unguarded direct Go inference; runtime digest/tag races remain |
| **Measurement** | Versioned workloads, repeated sweeps, TTFT/p95/RPS, quality and evidence gates; aggregate provider-reported token counters | Mostly single-machine tests; provider usage is untrusted and **not billable**; no verified causal serving speedup |
| **Evaluation** | Exact/normalized reference-answer checks, matched evidence and A/B/A/B drift review | String matching is **not** semantic/factual quality evaluation |
| **Control plane / Accounts** | FastAPI pinned-JWKS access token validation, opt-in local OIDC browser sessions/Redis, PostgreSQL org/project RBAC and durable deployments | Requires operator-supplied IdP/config; no hosted production tenant service |
| **GPU autoscaling research** | Bounded, offline worker-capacity policy and generation-fenced simulated desired/observed reconciliation with replay/cost safety tests | No actual GPU workers, cloud provider adapter, billing enforcement or autoscaling |
| **Public hosting / Google** | Opt-in Google ID-token BFF and pinned public JWKS refresh CLI; local-only network exposure guards | No real Google account login, HTTPS production BFF, public ingress or cross-tenant live acceptance |
| **Reviewer interface** | Go read-only operations console + separate FastAPI model manager and optional OIDC account console, with fixed local navigation | Not one shared login/session; real Mac browser and accessibility/screenshots still unverified |

**Stack:** Go · Python · FastAPI · Ollama / llama.cpp · PostgreSQL / SQLAlchemy (optional) · Docker Compose (local) · GitHub Actions.

## System architecture

```mermaid
flowchart LR
    Client[Local chat client] --> Gateway[Go inference gateway]
    Gateway --> Admission[Validation and bounded admission]
    Admission --> Ollama[Local Ollama / open-weight model]
    Runner[Python benchmark and evaluation] --> Gateway
    Runner --> Evidence[Private evidence bundles]
    Operator[Local model manager] --> API[FastAPI control plane]
    API -. optional .-> DB[(PostgreSQL / Redis)]
    Gateway -. optional JWT and SQL project grants .-> API
    Reviewer[Read-only reviewer console] --> Gateway
```

The Go gateway has an explicitly opt-in pinned-local Control API authorization seam that can check current JWT/SQL project permission and deployment-ready model identity, but **default unguarded local inference does not use it**. Dashed connections are opt-in, not a production security boundary. See [security constraints](SECURITY.md), [architecture decisions](docs/architecture/adr/), and [current engineering status](docs/PROJECT_STATUS.md).

## Reproducible evidence: an observed local experiment

The [October 13, 2026 case study](docs/benchmarks/experiments/2026-10-13-ollama-parallelism.md) compares the **Ollama setting** `OLLAMA_NUM_PARALLEL=1` with `2` (not a Metriqen scheduler optimization) for `llama3.2:1b` Q8_0 on a developer-operated Apple M2 with Metal.

| Offered concurrency | P=1 successful requests/s | P=2 successful requests/s | Observed change |
| ---: | ---: | ---: | ---: |
| 1 | 0.1566 | 0.1505 | −3.895% |
| 2 | 0.1811 | 0.2431 | **+34.235%** |
| 4 | 0.2101 | 0.2374 | +12.994% |

Each setting had 9 runs (3 repeats at concurrency 1/2/4), **324/324 measured requests succeeded**, and the separate 36-question reference checks produced **31/36 exact** and **33/36 normalized** matches in both settings.

**Interpretation:** these are sequential, operator-observed **descriptive** results. Concurrency 1 throughput regressed; the study was not randomized, raw files remain private, and CI cannot independently attest runtime slots or hardware. It establishes **neither a causal speedup nor a production performance claim**. Follow-up and newer private runs must not be conflated with the published October 13 comparison.

[Full experiment and methodological limits](docs/benchmarks/experiments/2026-10-13-ollama-parallelism.md) · [Versioned performance workload](docs/benchmarks/workload.v1.jsonl) · [Versioned quality workload](docs/nlp-eval/workload.v1.jsonl) · [Benchmark protocols](docs/benchmarks/repeated-sweep.md)

**Faster prospective P2 operator workflow:** [guarded single-phase collection and finalization](docs/benchmarks/phase-runner.md) generates a fresh AC/pinned-runtime preflight, nine actual concurrency runs and 36 reference-quality samples per manually configured A1/B1/A2/B2 phase, followed by explicit operator-reviewed evidence finalization. A companion `tools.benchmark.four_phase_review` performs strict offline preflight/chronology/quality binding and renders the three private aggregate outputs from four directories in one step. Nothing runs automatically in GitHub CI on the Mac. **On October 20, the operator reported a complete A1/B1/A2/B2 real local sweep and private consistency review PASS; human P2 acceptance is still pending.** The [sanitized four-phase reviewer report](docs/benchmarks/experiments/2026-10-20-ollama-parallelism-abab.md) records all concurrency medians, matched quality, 1,296/1,296 successful requests, **reversed candidate effects and large same-setting drift**, plus runtime-slot/power evidence gaps. This study does **not** establish a reproducible Ollama speedup or a Metriqen-owned P3 optimization.

**October 21 Metriqen-controlled FIFO admission A/B (descriptive, not a speedup):** a local operator collected queue depth `0` versus `2` using the same Ollama parallelism `2`, pinned model and workload, with 12 timed runs and 432 measured requests per phase plus 36 reference-quality completions each. The private offline raw-evidence tradeoff reviewer returned consistency PASS. Candidate B improved completed admissions from **144/432 to 252/432** and decreased client-observed HTTP 429s from **288 to 180**, but its successful goodput **declined at every tested concurrency (4/6/8/12)** and overloaded successful-only p95 latency/TTFT generally worsened. The reference scores were unchanged (31/36 exact; 33/36 normalized) but are narrow proxies, not semantic quality guarantees. [Read the October 21 descriptive aggregate, limitations and regression table](docs/benchmarks/experiments/2026-10-21-fifo-admission-overload.md). **No causal inference speedup or formal P3 acceptance is claimed.** The queue remains opt-in; raw Mac reports stay Git-ignored.

## Interview-ready technical walkthrough (draft)

The [evidence-grounded recruiter interview guide](docs/PORTFOLIO_INTERVIEW_GUIDE.md)
provides a **proposed**, operator-led 2–3-minute demo sequence and
answers to questions about Go/FastAPI architecture, TTFT, FIFO
reliability-versus-latency trade-offs, quality evaluation, identity and
GPU simulation. It does **not** claim that a demo video, P1–P6
sign-off, causal inference speedup or released v1.0 currently exists.

## P3 — AC-powered, operator-controlled SSE buffer A/B/A/B

The [Mac AC/pinned-digest A1/B1/A2/B2 collector](docs/benchmarks/sse-abab-ac-operator.md)
measures the exact **same loopback Go gateway** at its default 1 KiB
versus explicitly selected 4 KiB SSE relay buffer. It **never restarts**
servers, touches credentials or changes model/GPU settings. Plan-only
`python3 -m tools.benchmark.sse_abab plan` makes no requests; one
explicitly selected phase uses `collect --execute` only after the
operator manually starts and verifies the correct gateway mode. A
four-phase `review` reports descriptive RPS/p95 TTFT/p95 latency and
failures including drift, but always leaves P3 optimization and
model-quality acceptance **unverified**, regardless of the results.

## P3 — candidate Go SSE relay read-buffer change (source-tested only)

A deliberately small, **opt-in** [SSE 1 KiB→4 KiB relay chunk candidate](docs/benchmarks/sse-relay-buffer-candidate.md)
seeks to reduce per-read gateway copy/flush overhead during buffered
stream bursts. **Default remains 1 KiB**; only the exact operator startup
setting `METRIQEN_SSE_RELAY_BUFFER_BYTES=4096` enables the candidate.
It preserves per-read flush and terminal/usage/cancellation controls.
Go's **synthetic CPU** benchmark
and regression checks can run without the Mac on AC power; there is **no
validated real Ollama/TTFT/p95/goodput speedup**, and a real paired gateway
before/after experiment is still required for P3.

## P3 — diagnose actual serving-path overhead before optimizing

An [opt-in macOS native-Ollama versus Go-gateway ABBA diagnostic](docs/benchmarks/gateway-overhead-diagnostic.md)
now uses the same fixed 36-prompt workload, pinned local model, matched
streaming request caps and concurrency 1/2/4, recording every outcome,
p95 latency, first-content TTFT and successful RPS under
`reports/local/`. **Default command is plan-only**:

```bash
python3 -m tools.benchmark.gateway_overhead
```

Actual local inference requires deliberate `--execute`, a real exact
Ollama digest, AC power and operator-reviewed Ollama/gateway settings.
**This is an overhead diagnostic, not a new performance optimization or
causal speedup evidence.** Use its results to pick one isolated
Metriqen-controlled change and remeasure matched gateway baseline/candidate.

## P4 — accessibility and mobile reviewer controls (source-tested)

The localhost Go Operations console now offers an explicit **Pause auto /
Resume auto** control for its five-second read-only metrics polling; manual
Refresh remains available while paused. Unchanged health summaries no longer
trigger repeated screen-reader live-region updates. The Model Manager keeps
44px keyboard-visible mobile navigation targets. This improves the source
behavior **without** storing preferences, making inference calls, or changing
the login security boundary. [Manual Safari/VoiceOver acceptance remains
required](docs/operations/portfolio-local-reviewer-journey.md); synthetic
Node DOM tests do not establish real browser accessibility.

## P1 portfolio acceptance evidence (operator-run)

Once the actual Mac has completed the native Ollama/Go smoke and full
Stop/Start/Promote/Rollback lifecycle, use the [offline cross-report
consistency checker](docs/operations/p1-evidence-review.md) to produce a
private, sanitized review. Its result is **not** proof of GPU execution or
completion of P1, P2 or P3; independently reviewed browser evidence is
still required.

## Local deployment routes (opt-in)

The operator Model Manager now supports **persistent named local deployment
aliases** backed by SQLite. An approved, preloaded revision can be assigned
to a stable inference route, promoted to another approved revision, paused,
resumed and rolled back one step. The browser includes deployment controls
and a stable-name inference playground. This is **real local routing** but
**not** GPU worker provisioning, autoscaling, public authentication or
production deployment. [Operator contract and limits](docs/operations/local-deployments.md).

## Local inference monitoring (opt-in)

The Model Manager includes **Gateway Monitoring** with actual process-local inference,
queue and upstream-failure counters fetched from fixed loopback Go endpoints
through the protected FastAPI control API. Metrics refresh in the visible
connected browser and never log prompts. Counters reset when Go restarts;
mean post-admission duration is NOT p95, TTFT, throughput or an optimization
claim. [Monitoring runbook](docs/operations/local-inference-monitoring.md).

## Local model manager and Ollama lifecycle (opt-in)

An operator-only control API slice now discovers **installed** Ollama models, persistently registers their actual SHA-256 digests in private local SQLite, approves revisions, requests a five-minute **preload**, verifies the loaded-model identity, and can unload the matching approved model. A **responsive local Model Manager UI** at `http://127.0.0.1:8000/console/models` supports this workflow from a browser and includes a **single-turn inference playground** which checks registry approval, installed/loaded model digest, and forwards through the local Go gateway. It uses a memory-only local operator token. It is **disabled by default** and requires a separate local bearer secret; the Go inference route does **not** enforce registry approval yet. This is a functional *local model management* step, not a GPU deployment orchestrator or serving optimization. [Instructions and limits](docs/operations/local-model-registry.md).

## Real PostgreSQL tenant-authorization CI

A dedicated GitHub Actions job exercises the **checked-in PostgreSQL
migration** on a disposable PostgreSQL 16 service and tests JWT-authorized
project access, cross-organization constraints and grant revocation.
This complements the existing SQLite contract fixtures; no PostgreSQL
server is required on your Mac for the offline portfolio demo.
[Exact CI evidence boundaries](docs/operations/postgres-ci.md).

## One-command offline portfolio demo

Review Metriqen's **real Go gateway** without installing Ollama, downloading a model, or providing an API key. From the repository root (Go 1.23+, Python 3.12+):

```bash
python3 -m tools.demo.offline
```

The demo builds the gateway, starts a deterministic synthetic HTTP upstream on **loopback only**, verifies non-streaming chat, SSE streaming, model filtering, upstream failure metrics, a bounded 4-active/2-waiting queue, overload HTTP 429, safe queue handoff and valid-versus-truncated SSE terminal markers, then shuts down both temporary services. It prints machine-readable JSON with **18 contract checks** and explicit `model_inference_executed: false` / `performance_measurement: false`. This is a software-behavior demo, **not** an LLM speedup or model-quality benchmark. It does not interfere with an existing Ollama instance or the main gateway.

[Demo procedure, precise checks and limits](docs/operations/offline-portfolio-demo.md) · [Existing Go + Python synthetic E2E tests](docs/operations/e2e-contract-validation.md)

## Read-only Local Operations Dashboard

With the inference gateway running on loopback, open **http://127.0.0.1:8081/console** in a browser. The embedded, responsive dashboard displays gateway and Ollama API health, FIFO capacity, inference outcome counters, categorized upstream failures, and a clearly labeled mean post-admission handler duration from existing read-only endpoints. It uses **no Node runtime, CDN or external analytics**; it does not generate text or modify inference scheduling.

It is an **unauthenticated read-only local development console**, even when optional bearer protection is enabled for the chat route. This is not a secure production deployment or an LLM-performance measurement. The dashboard is not registered in health-only deployments. [Runbook and limits](docs/operations/local-console.md).

## Optional local inference bearer protection

For extra defense-in-depth on loopback, set `METRIQEN_GATEWAY_BEARER_TOKEN`
to an operator-managed random secret of 32–256 printable ASCII bytes.
Only `POST /v1/chat/completions` then requires
`Authorization: Bearer <token>`; wrong or missing credentials fail
before admission or prompt forwarding. The option is **off by default**,
and the dashboard/health/metrics remain unauthenticated and local-only.
This is **not** integrated JWT/RBAC or permission to expose the service.

[Local shared-secret configuration and limits](docs/operations/local-bearer-token.md)

## Google public signing-key snapshot (local operator)

Google browser OIDC still requires an owner-owned OAuth Web Client,
authenticated Redis and PostgreSQL. The optional
[operator-invoked JWKS tool](docs/operations/google-oidc-local.md) can now
retrieve **only Google's public RSA signing keys** from the fixed Google HTTPS
key endpoint, validate them and save an owner-private local snapshot:

```bash
python3 -m tools.identity.google_jwks --refresh
python3 -m tools.identity.google_jwks --check
```

A future intentional rotation uses `--refresh --replace` and FastAPI restart.
This does not expose OAuth secrets, perform Google login, refresh keys
automatically, or enable public hosting.

## Public HTTPS hosting is not enabled

The current Metriqen browser sessions, local operator tools, Go gateway and
Ollama backend are **development-only**. Do not expose ports 8000/8081
publicly or assume Google-login code/CI implies a production SaaS.
The [public deployment boundaries](docs/security/public-deployment-boundaries.md)
and offline CI exposure guard specify required separate HTTPS, identity,
PostgreSQL/Redis, project isolation and private GPU readiness acceptance.

## GPU fleet reconciliation contract (simulated)

The [revision-fenced simulated GPU fleet reconciler](docs/operations/gpu-worker-reconciliation.md)
can turn a bounded scaling policy decision into an expiring intent, reject
outdated/duplicate/concurrent requests, recheck live demand and simulate
desired-vs-observed worker state/acknowledgement. **It does not connect to any
GPU provider or modify cloud resources**. Real provider authentication,
distributed fencing, worker draining and billing guardrails remain pending.

## GPU worker sizing policy (offline only)

A new [provider-neutral scaling policy](docs/operations/gpu-autoscaling-policy.md)
can calculate a **recommended** GPU worker count from trusted aggregate
queue, in-flight, cooldown, idle-time and estimated spending limits. It is
fully offline, runs in source CI, and **never** provisions GPU resources.
Provider-side authenticated scaling, actual GPU workers, account billing
limits, public HTTPS and real multi-user access are **not implemented**.

## One-command local demo (Mac)

With the project's virtual environment installed and the `llama3.2:1b`
weights already present locally, start or reuse the loopback Ollama, Go
gateway and opt-in Model Manager using:

```bash
bash scripts/start-local-demo.sh
```

The script opens `http://127.0.0.1:8081/console` and
`http://127.0.0.1:8000/console/models`, retains a private operator
token, preloads the installed model, and checks one real local inference.
It does **not** auto-approve a model, create OIDC users, expose public
services, benchmark a speedup or sign off P1–P6.
See [macOS demo startup and failure handling](docs/operations/start-local-demo.md).

## Quickstart — local inference

**Requirements:** Go 1.23+; locally installed [Ollama](https://ollama.com/) with `llama3.2:1b` pulled. Python 3.12+ is used for analysis and tests. All traffic must remain on localhost.

1. Ensure one local Ollama instance is running on `127.0.0.1:11434`. For example, pull the model with `ollama pull llama3.2:1b`; do not start a second instance if Ollama is already running.
2. In a separate terminal, start the Go gateway:

   ```bash
   cd services/inference-gateway
   METRIQEN_UPSTREAM_URL=http://127.0.0.1:11434 go run ./cmd/server
   ```

3. From another terminal, verify health and a non-streaming completion:

   ```bash
   curl -fsS http://127.0.0.1:8081/health/live

   curl -fsS http://127.0.0.1:8081/v1/chat/completions \
     -H 'Content-Type: application/json' \
     -d '{"model":"llama3.2:1b","messages":[{"role":"user","content":"Define time to first token in one sentence."}],"temperature":0,"max_tokens":64,"stream":false}'
   ```

For streaming SSE, opt-in `METRIQEN_ALLOWED_MODELS`, or the **experimental FIFO queue** `METRIQEN_QUEUE_DEPTH`, follow the [local inference runbook](docs/operations/local-inference.md). The queue is **disabled by default**, keeping the baseline gateway's immediate HTTP 429 overload behavior. Enabling the queue changes the experimental configuration.

## Tests and repository layout

From the repository root, after installing the Python control API development dependencies (see [CONTRIBUTING.md](CONTRIBUTING.md)):

```bash
make test
```

CI separately runs Python control API, **an isolated PostgreSQL 16 migration-backed integration job**, Go race-enabled and vet, cross-service E2E, benchmark contract, and NLP evaluator tests. **CI uses synthetic/loopback fixtures, not the developer's private Mac inference reports.**

```text
services/control-api/       FastAPI control plane, identity and RBAC seams
services/inference-gateway/ Go chat gateway and admission scheduler
tools/benchmark/            Sweeps, evidence validation and drift review
tools/nlp_eval/             Reference scoring and local quality runner
docs/architecture/adr/      Architecture decision records
docs/benchmarks/            Workloads, experiment protocols, case study
docs/operations/            Local inference and validation runbooks
tests/e2e/                  Go gateway + Python client integration tests
```

**Reviewer briefing:** [Engineering portfolio, runnable demo and interview discussion](docs/PORTFOLIO.md).

**Read next:** [Project scope and verification matrix](docs/PROJECT_STATUS.md) · [Architecture decisions](docs/architecture/adr/) · [Roadmap](ROADMAP.md) · [Contributor workflow](CONTRIBUTING.md) · [Repository maintenance](docs/REPOSITORY_MAINTENANCE.md) · [Security](SECURITY.md).

## Security, limitations and license

- **Development-only:** legacy local inference can be unauthenticated; an optional separate local bearer token and opt-in JWT/project guards exist but do not provide production-grade identity, tenant isolation, security audit or TLS termination. **Do not expose it publicly.**
- The current implementation does **not** include vLLM GPU serving, production deployment, optimized GPU memory scheduling, cost accounting, model training, or validated throughput improvements caused by Metriqen's new FIFO queue.
- Benchmark reports and prompt/response artifacts under `reports/local/` are intentionally Git-ignored. Human-attested evidence does not cryptographically prove execution.
- **License:** [MIT License](LICENSE), Copyright © 2026 Md Naim, for the original repository software and documentation the copyright holder is entitled to license. Commercial use, redistribution, modification and sublicensing are permitted **with the license/copyright notice retained**. Third-party dependencies, model weights, datasets and separately licensed materials remain under their own terms. See [licensing and third-party boundaries](docs/operations/licensing-and-third-party.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

**Maintainer:** [Md Naim](https://github.com/naim-munshi) · Tokyo Polytechnic University, Faculty of Engineering.

## Identity, user data, Redis and load balancing

A verified OIDC access token can now create/read/update **only its own** PostgreSQL-backed profile through `/api/v1/me` when the local IdP verifier and DB have been explicitly configured and migrated. The `/api/v1/me` token-authenticated route is **not itself** a browser sign-in implementation; a separate opt-in browser OIDC login now exists, but it has not passed real-provider operator acceptance. The local Model Manager operator token does not authenticate user profiles. See the [account runbook](docs/operations/verified-user-profiles.md) and [target architecture and security review](docs/architecture/identity-data-redis-load-balancing.md). An optional **Redis Lua-backed account-write quota** (20 operations/minute-ish first-hit window per verified identity) is implemented but requires a separately operated authenticated loopback Redis server and remains unverified against live Redis. An **opt-in loopback OIDC Authorization Code + PKCE browser login/logout and Redis session flow** is now implemented, with a PostgreSQL-backed My Account page, state/nonce verification and CSRF on writes. No external IdP is configured or live-verified, and production HTTPS/Secure cookie conversion is outstanding. See the [browser login runbook](docs/operations/browser-oidc-login.md). GPU workers and production load-balanced serving remain planned.

## Optional loopback HAProxy gateway replicas

A **local-only** HAProxy configuration now demonstrates least-connection routing across two Go inference gateway processes (ports 8081 and 8082), exposing only `POST /v1/chat/completions` on 127.0.0.1:8090. The Model Manager may select this **fixed, operator-configured** local listener with `METRIQEN_LOCAL_CHAT_GATEWAY_PORT=8090`; no client-chosen upstream URL is accepted. [Operator setup and security limitations](docs/operations/local-ha-proxy.md). This is **not** a production load balancer, verified SSE performance gain, multi-tenant gateway authorization or increased Ollama GPU capacity.

## Organization and project data management (OIDC + PostgreSQL)

Verified JWT users and signed-in browser sessions can now **create organizations, list only their own memberships, create projects under authorized organizations and list only projects visible through PostgreSQL grants**. New organization and creator-owner membership insert in one transaction. The My Account portal offers organization/project creation and project browsing; browser writes require CSRF. No self-assigned roles, caller-selected organization IDs or JWT permission claims are trusted. This is **local opt-in data CRUD**, not a production tenant administration service. Separate opt-in **verified-subject team invitation, acceptance, cancellation, member revocation and audit** endpoints now exist, with transaction-backed PostgreSQL behavior and CSRF-protected browser actions. They do not send email invitations or automatically authorize unguarded Go inference. [Data management](docs/operations/workspace-data-management.md) · [Team invitation/security boundaries](docs/operations/team-invitations.md).
