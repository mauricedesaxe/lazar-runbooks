# Stack and architecture defaults

Choose mature, boring technology with broad production use, stable maintenance, and clear documentation. A newer or narrower tool needs a concrete benefit for a current problem. Reuse established libraries for parsing, error handling, and telemetry rather than writing bespoke mini-frameworks.

```mermaid
flowchart TD
    Client["Browser / Client<br/>React + TanStack or Astro"] --> App["Single Deployable App<br/>Domain-organized modules"]
    App --> DB[("Postgres<br/>Authoritative store + Job queue")]
    App --> Obj["S3 / R2<br/>Direct signed-URL uploads"]
    App --> Ext["External APIs & AI Providers<br/>Direct calls + Boundary schemas"]
    App --> Obs["Wide Events & Traces<br/>OpenTelemetry + W3C Trace Context"]
```

## Application shape

- **Build one deployable application by default.** One process keeps data, transactions, and reasoning together and scales further than most products ever need. Organize internally by business domain (`billing/`, `orders/`), not into microservices.
- **Justify every extra service.** Splitting out a second deployable or serverless tier requires a concrete scaling, isolation, ownership, or deployment boundary you actually feel today.

## Data storage

- **Default to Postgres.** Use Postgres on a dedicated host for web-hosted applications.
- **Use SQLite with Litestream** only for local-first apps, desktop tools, CLIs with a local store, or edge/IoT devices. [Lazar Library](https://github.com/mauricedesaxe/lazar-library) is one working implementation of a local store on SQLite, with Litestream setup steps (MIT + No Claude, MITNC-1.0; its search needs Gemini and TurboPuffer accounts).
- **Skip a database** for static blogs, documentation sites, and small catalogs.
- **Keep one authoritative store per piece of state.** Do not add Redis, a read replica, or a separate search index until you have a measured problem, a sync strategy with named failure modes, and an accepted operational cost. Use Postgres full-text search and native indexes before adding another system.
- **Use native database features.** Use transactions, constraints, indexes, and SQL directly. Avoid ORM abstractions that erase database capabilities to preserve a hypothetical database swap. Keep durable domain data exportable.

## Hosting and file storage

- **Prefer managed platforms.** Choose the smallest managed host that runs the workload cleanly. Kubernetes, self-managed VM fleets, and sprawling infrastructure-as-code require a current operational or compliance reason.
- **Store uploads in S3-compatible object storage (Cloudflare R2 default).** Keep metadata in Postgres. Upload large files directly from clients using short-lived signed URLs instead of streaming bytes through application servers.

## Background jobs

- **Use a database-backed job queue by default** (for example Graphile Worker in TypeScript or River in Go).
- **Enqueue jobs in the same transaction as the business write.** This eliminates dual-write bugs and avoids needing a separate broker or outbox daemon.
- **Make every job idempotent.** Keep retry policies beside the job definition and test the seam from enqueue through final state deterministically.

## Feature flags and realtime transport

- **Store simple feature flags in the authoritative database.** Adopt a managed flag service only when targeting, audit trails, or experimentation justify it. Give every temporary flag a removal condition.
- **Pick realtime transport by event shape:**
  - **Polling:** updates can arrive on an interval and a cacheable read is cheap.
  - **Server-Sent Events (SSE):** one-way live updates from server to browser.
  - **WebSockets:** bidirectional traffic or low latency that polling cannot meet.
  - **Webhooks:** signed, idempotent inbound server-to-server events.
- Account for reconnects, ordering, backpressure, authentication, and platform connection limits on every persistent stream.

## Progressive API resilience

Start every external API integration as a single plain call, validated at the boundary with typed failures. Add resilience primitives only after observing the failure they address (in tests, logs, or documented upstream limits):

1. **Retry with jittered backoff** for observed transient errors (caller classifies which errors are retriable).
2. **Rate limiter** when upstream publishes a quota you can hit.
3. **Bounded parallelism (semaphore)** when concurrent bursts hurt upstream or your own connection pool.
4. **In-flight deduplication map** when duplicate concurrent requests for the same key actually occur.
5. **Circuit breaker** when an unhealthy upstream keeps failing and retries amplify the outage.

When combining multiple layers, compose outermost first: in-flight deduplication, rate limiter, semaphore, circuit breaker, retry, then the raw call. Keep state in memory unless multiple instances must enforce a shared global limit.

## Frontend defaults

- **Use React for interactive interfaces.** Pick TanStack Start, React Router, or Django + Inertia.js + React for server-rendered apps; use Astro for content-heavy sites; use an SPA for dense, long-lived interactive tools.
- **Aim for the Doherty threshold (~400 ms).** Interfaces should feel native, immediate, and keyboard accessible. Use optimistic updates when rollback is safe, and show honest progress indicators when waiting on real network work.
- **Keep state minimal.** Start with built-in React state and URL search parameters (for reloadable, shareable view state). Add TanStack Query for non-trivial server state, and add a form or client-state library only when complexity demands it.

## AI features

Treat every LLM call as an external API integration with three extra constraints: non-determinism, per-request spend, and silent quality degradation.

- **Call providers directly by default** (Anthropic, OpenAI, Google Gemini). Aggregators like OpenRouter are optional, not default, because they can hide native provider capabilities. Favor cost-efficient models (such as Gemini) where quality meets the bar. Self-hosting requires a hard requirement such as data residency or regulation.
- **Use constrained classifiers for fixed-label decisions.** Do not invoke a general generative model for a simple yes/no or taxonomy classification when a dedicated classifier or structured constrained output fits better.
- **Track spend on every metered call** whenever users, loops, or untrusted input can trigger requests. Record user, request ID, provider, model, input/output tokens, estimated cost, status, and timestamps so anomalies are immediately attributable.
- **Fail loudly instead of silently falling back.** When a model provider goes down, surface the error and alert operations rather than silently routing to a weaker model that produces subtle bad outputs. If a fallback chain is unavoidable, log which provider served every request.
- **Version prompts and build evals from real feedback.** Store prompts with explicit version IDs (in the database or an eval platform). Attach a feedback control to every AI output storing input, output, model, and prompt version. Build eval suites from real user feedback rather than synthetic upfront lists, prefer deterministic assertions over LLM-as-judge wherever an answer is structured, and gate settled features on overall baseline score regressions in CI.
