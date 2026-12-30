# New project kickoff

Run this checklist on day one when starting a new repository or adopting an existing one. Getting CI, preview deploys, strict linting, and observability wired before feature code lands prevents months of compounding friction.

## 1. Repository and Git hygiene

- [ ] Choose a single deployable repository structure organized by business domain (`billing/`, `orders/`), not technical layers.
- [ ] Configure `.gitignore` (include `.hypothesis/`, `testdata/rapid/`, local `.env*`, build artifacts) and `.gitattributes` (mark machine-generated files `linguist-generated=true`).
- [ ] Avoid append-only conflict hotspots: do not require every PR to edit a single shared `CHANGELOG.md` or monolithic registry file.
- [ ] Enforce conventional commit subjects (`type(scope): summary`) in CI.
- [ ] Declare where decisions, specs, and research live in the repository's own instructions file, following [checklists/project-knowledge.md](project-knowledge.md).

## 2. CI and preview deployments (first priority)

Follow [checklists/ci-and-delivery.md](ci-and-delivery.md):

- [ ] Wire GitHub Actions Tier 1 (formatting, strict lint, type check, compile) on every pull request.
- [ ] Wire Tier 2 (touched/relevant deterministic tests) under a hard 5-minute budget.
- [ ] Wire Tier 3 (full test suite + real-engine migration check) on merge batches or coalesced post-merge `main` runs with `cancel-in-progress: true` and a moving `lkg` tag.
- [ ] Enable automatic per-PR preview deployments for web apps with automatic teardown on PR close.
- [ ] Configure concurrency groups and runner slots to bound compute instead of throttling open tasks.

## 3. Language tooling and strict linting

Pick the matching guide under `defaults/languages/` and lock dependencies with reproducible lockfiles:

- [ ] **TypeScript:** `tsconfig.json` strict mode, Oxlint + Prettier, Zod at boundaries, Vitest + Playwright + `fast-check`.
- [ ] **Python:** `uv` with committed `uv.lock`, Ruff strict profile (`PLR0917` max 2 positional args, `FBT`, `S`), `mypy --strict`, Pydantic + `returns`, pytest + `inline-snapshot` + Hypothesis.
- [ ] **Go:** `gofmt`, `golangci-lint` (`exhaustive`, `gochecksumtype`, `errorlint`, `wrapcheck`), `fp-go/v2` for typed pipelines, `sqlc`, `go-playground/validator`, `rapid`.

## 4. Data, storage, and background work

Follow [defaults/stack-and-architecture.md](../defaults/stack-and-architecture.md) and [checklists/database-migrations.md](database-migrations.md):

- [ ] Provision Postgres as the single authoritative store (or SQLite + Litestream for local/CLI tools). If that local store holds notes or records, [Lazar Library](https://github.com/mauricedesaxe/lazar-library) is one working implementation (MIT + No Claude, MITNC-1.0; its search needs Gemini and TurboPuffer accounts).
- [ ] Configure forward-only SQL migrations tested against real Postgres in CI (both empty DB and production-shaped seed).
- [ ] Add a Postgres migration linter (such as Squawk) to catch unsafe table locks.
- [ ] Provision S3-compatible object storage (Cloudflare R2 default) for binary uploads via short-lived signed URLs.
- [ ] Use a database-backed job queue (Graphile Worker or River) only once async work is actually needed, enqueuing inside the business transaction.

## 5. Observability and error boundaries

Follow [checklists/observability.md](observability.md):

- [ ] Parse and validate all environment configuration once at process startup using a schema library; panic immediately on invalid config.
- [ ] Add request middleware that initializes one wide event per request, propagates W3C Trace Context, and emits once at the response boundary.
- [ ] Allowlist logged fields (zero secrets, tokens, or raw bodies) and keep production debug logging off.
- [ ] Add one top-level uncaught-exception handler at the process edge for panics; return typed domain errors for expected failures.
- [ ] For APIs, log scrubbed request inputs from day one so future schema refactors can run request-replay diffs.
- [ ] For AI features, track per-request token usage and cost, fail loudly on provider outages, and attach user feedback controls to build real eval datasets.
