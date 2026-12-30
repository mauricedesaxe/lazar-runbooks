# Observability

Adapted from Boris Tane's [Logging Sucks](https://loggingsucks.com/). A deployed service emits **one wide event (canonical log line) per request per service**, enriched with business context as the request executes and written once at the response boundary.

Scattered `logger.info("entered handler")` and `logger.debug("query succeeded")` lines create noise without answering why a specific user's request failed. A local script or CLI needs none of this.

## Build one wide event per request

Give each incoming request one request-scoped event object (never a shared module global so concurrent requests stay isolated). Middleware initializes it at entry, domain handlers attach business facts as they happen, and the response boundary attaches final status, outcome, and monotonic duration before emitting once.

Capture high-cardinality identifiers (request ID, trace ID, opaque user ID, order ID) and high-dimensionality fields so operators can filter, group, and correlate incidents without adding new log statements and redeploying.

| Context | Fields to capture when relevant |
| --- | --- |
| Correlation | `request_id`, `trace_id`, `service`, propagated W3C Trace Context |
| Runtime | `env`, `region`, `deploy_id`, `version` |
| Request | `method`, normalized `route`, HTTP `status`, `duration_ms` |
| Business | Opaque `user_id` (when diagnosis needs it), `account_tier`, `order_id` / entity ID, amounts with units (`amount_cents`), `outcome` |
| Decisions | Evaluated `feature_flags`, dependency outcomes, `retry_count` |
| Failure | Safe `error.type`, stable `error.code`, `error.retriable` boolean or explicit `unknown` |

Example wide event:

```json
{
  "request_id": "req-123",
  "trace_id": "trace-456",
  "service": "checkout",
  "deploy_id": "deploy-789",
  "version": "2.4.1",
  "route": "/checkout",
  "user_id": "usr-123",
  "account_tier": "paid",
  "order_id": "ord-456",
  "feature_flags": { "checkout_v2": true },
  "amount_cents": 4200,
  "status": 409,
  "outcome": "failure",
  "duration_ms": 83,
  "error": { "type": "InventoryConflict", "code": "out_of_stock", "retriable": false }
}
```

- Record returned business failures in the wide event even when the HTTP status is `200`.
- Finalize at the real response boundary, covering handled errors, client aborts, and stream completion. Remember that a `finally` block does not survive a hard process crash, so do not assume exactly-once log delivery.
- Use the framework's existing context propagation (for example `AsyncLocalStorage` in Node, `contextvars` in Python, `context.Context` in Go) rather than building a custom logging framework.

## Keep fields safe

- **Allowlist fields explicitly.** Never dump raw request bodies, query strings, cookies, authorization headers, API keys, or secrets into events.
- **Minimize personal data.** Require a stated diagnostic reason before logging PII, and prefer opaque internal IDs over emails or names.
- **Keep unbounded IDs out of metric labels.** High-cardinality values belong in wide events and traces, never in Prometheus/OpenTelemetry metric tags where they cause cardinality explosions.
- **Use structured safe error fields.** Raw exception messages and stack traces can accidentally embed connection strings or tokens.
- **Never let telemetry break the app.** Export failures must never replace a real response or mask an application error.

## Spans, queries, and vendors

- **Use OpenTelemetry and W3C Trace Context** for cross-service correlation. An enriched root service span can act as the wide event itself; avoid emitting duplicate copies unless two tools serve distinct purposes.
- **Buy observability before self-hosting it.** Use a managed columnar log/trace platform for operational telemetry and a dedicated LLM trace/eval tool for AI features, correlated by the same `trace_id` or `request_id`.
- **Verify real queries.** Confirm you can answer concrete operational questions against your backend's actual schema, such as failure rates grouped by `account_tier` and `version`:

```sql
SELECT account_tier, version, count(*) AS failures
FROM request_events
WHERE outcome = 'failure'
GROUP BY account_tier, version;
```

## Tail sampling after the outcome

Only sample successful traffic once ingest cost is a real problem. When you do sample, decide **after** the request finishes (tail sampling), never before (head sampling):

- Keep **100% of errors** (before any quota limit).
- Keep **100% of slow requests** above the service's measured latency threshold.
- Keep **100% of explicitly flagged users or debug sessions**.
- Keep **1% to 5% of ordinary successful requests** (raise temporarily during an investigation, then restore).
- Account for the sampling rate whenever aggregating counts or totals.

Add metrics and alerts only when an SLO or a human on call actually acts on them (critical production downtime and missed background jobs first).

## Observability checklist

- [ ] Every HTTP/RPC request emits one enriched wide event at completion.
- [ ] W3C Trace Context propagates across every downstream call and background job.
- [ ] Event fields are allowlisted; zero secrets, tokens, raw bodies, or unbounded metric labels.
- [ ] Errors, slow requests, and flagged sessions bypass sampling via tail sampling.
- [ ] Production debug logging is off by default.
