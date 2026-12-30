# Testing and proof

Tests exist to guard real behavior, not to inflate line coverage or mirror implementation details. Prefer the highest test layer that stays deterministic, and prove every meaningful change against the real system before shipping.

## The six testing rules

1. **Intent.** Test only stated intent: a user requirement, an explicit contract, or a real bug being fixed. Name that intent in the test title ("charges a 5-minute grace window at zero cost", not "computeFee works").
2. **Fixture.** Use realistic data and recorded fixtures for external boundaries rather than invented minimal stubs.
3. **Failure.** Every test must fail on a describable bug. Expected values are typed, derived from inputs, or read from a single authoritative constant, never computed by the code under test.
4. **Layer.** Use the cheapest layer that actually crosses the seam where bugs live. A test across two real modules or a real database beats ten isolated unit tests with mocks.
5. **Owner.** One test owns each invariant. Do not copy assertions across five files.
6. **Gate.** Fast deterministic tests (under 5 minutes) run on every PR; slow full suites and end-to-end journeys run in Tier 3 batches or post-merge (see [checklists/ci-and-delivery.md](ci-and-delivery.md)).

## Fewer, longer workflow tests

Following [Kent C. Dodds's testing principles](https://github.com/kentcdodds/kody/blob/main/docs/contributing/testing-principles.md#principles), prefer fewer, longer workflow tests over dozens of tiny isolated setups. One clean fixture setup followed by the full user journey catches state transitions and integration bugs while running faster and breaking less often during refactors.

- Use inline snapshots (`toMatchInlineSnapshot` in Vitest, `inline-snapshot` in pytest) for structured transformations so reviewers read exact outputs in the diff.
- Never add `.skip`, `.only`, or environment-guarded skips. Never weaken an assertion, timeout, or lint rule to make a red build pass.
- Heavy mocking earns its place only when nothing deterministic can run locally. "The real database is slower" is not a valid reason to mock Postgres with SQLite.

## Bug-fix regression workflow

When fixing a bug with a clear, cheap test path:

1. Reproduce the bug first and identify the narrowest executable test layer that observes it.
2. Write the failing regression test encoding the intended behavior.
3. Run the test before changing production code and confirm it fails for the exact intended reason.
4. Apply the smallest root-cause fix.
5. Rerun the regression test and nearby checks, confirming they pass.

If a unit or integration test would require brittle mocks or disproportionate setup, do not write a bad test. State why and run the closest real verification instead (for example a scripted reproduction or live browser check).

## Property-based tests with mutation break-checks

Use property-based testing for parsers, serializers, round trips, normalizers, and state machines (`fast-check` in TypeScript, `Hypothesis` in Python, `rapid` in Go). Keep example tests for named edge cases and bug reports; skip property tests for thin glue code.

A property test that never failed proves nothing because a weak generator passes on broken code. Follow this sequence:

1. **State each invariant in plain English first** before writing code (for example: "`decode(encode(order)) == order` for every valid order").
2. **Generate realistic edge shapes** (empty values, single items, escaping, non-ASCII, boundary numbers).
3. **Run until green on the real code.**
4. **Deliberately break the implementation once per property** (for example drop a validation branch or corrupt encoding), run the property, and verify it fails for the intended reason.
5. **Replay the shrunk failing seed/example** against the broken code to confirm deterministic reproduction, then restore the real code and confirm it passes.

## Real end-to-end proof

Unit tests and isolated component stories do not prove that a shipped feature works for a real user.

- **Exercise the whole real stack.** Before approving a user-facing or cross-service change, run against a real database, the real built application, a real browser, and real model calls whenever an AI model is in the path. Staged or hand-edited model replies are not proof.
- **Prefer per-PR preview deployments** over local dev servers whenever available, because previews match production build and packaging.
- **Cover the full surface in browser QA:**
  - Happy path end to end.
  - Every acceptance criterion explicitly exercised.
  - Validation errors, loading state, empty state, and error/unavailable state ("genuinely empty" and "it broke" are distinct screens).
  - Keyboard navigation, focus order, and mobile viewport (390x844).
  - Authorization boundaries tested by attempting unauthorized actions, not by trusting hidden UI buttons.
  - Browser console checked at error level (red console errors are bugs).
- **Pre-merge vs post-merge visual proof.** Projects with pre-merge approval gates capture screenshots and narrated proof videos (see [checklists/proof-videos.md](proof-videos.md)) on the PR preview before merge. High-throughput projects that fix forward merge on green Actions checks and run shared post-merge visual proof captures per batch.

## Pre-ship testing checklist

- [ ] New or edited tests fail against deliberately broken code and pass on the final version.
- [ ] Zero `.skip`, `.only`, weakened assertions, or mock-only tests where real seams can run.
- [ ] Every parser, serializer, or state machine has property tests verified by a mutation break-check.
- [ ] End-to-end proof exercised the real app, real database, real browser, and real model calls (for non-doc changes).
- [ ] Timing-sensitive tests pass repeated consecutive runs without sleeps or retries.
