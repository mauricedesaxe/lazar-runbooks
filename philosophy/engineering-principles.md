# Engineering principles

Software rots when complexity grows faster than a reader's ability to trace it. These principles optimize for long-term clarity, explicit domain models, and verifiable behavior.

## Simplicity and reader load

Maintainability is the work a reader must do to understand code. Track two axes: how many layers a reader must trace between question and answer, and how much hidden or mutable state they must hold in working memory.

- **Subtract before you add.** Remove dead code, redundant layers, and unnecessary flags first, then build on the simpler base.
- **Keep the call hierarchy flat.** Collapse one-caller wrappers, single-implementation adapters, and pass-through helpers. If answering "where does X come from?" and "what can change X?" takes more than 30 seconds or more than three layers, flatten the design.
- **Shrink state scope.** Prefer return values over mutation, locals over fields, fields over module state, and module state over globals. Derive values instead of keeping two fields in sync.
- **Design for observed usage.** Do not add validators, caches, retries, or extension points for hypothetical future requirements.
- **Redesign from first principles.** When a new requirement fights the existing shape, ask what you would build if that requirement had existed on day one. Migrate callers and delete legacy internal APIs in the same wave rather than leaving parallel paths alive.
- **Data structures and scaffold first.** Get core types and access patterns right before writing logic. Set up CI, linting, and test infrastructure before building features.
- **Design it twice.** When an architectural or UI choice is genuinely ambiguous, sketch two or three distinct approaches side by side before committing.

For deeper structural ownership heuristics (clear owners, thin boundary adapters, derived state, and lifecycle discipline), see [Jamon Holmgren's engineering principles gist](https://gist.github.com/jamonholmgren/cd2094d027e12d678f8bfb9712548f4d).

## Domain modeling and types

Encode business rules in data structures instead of scattering them across conditionals.

- **Make illegal states unrepresentable.** Replace boolean bags (`{ loading: boolean; error?: string; data?: T }`) with tagged unions (`loading | ready | error`).
- **Construct valid types instead of restricting loose ones.** Use a non-empty tuple `[T, ...T[]]` instead of repeating length checks. Model a time range as `{ start, durationMs }` instead of two timestamps guarded by a comment.
- **Brand semantic primitives.** Distinguish `UserId` from `OrderId`, and `Cents` from `Dollars`, so the compiler catches swapped arguments.
- **Strengthen types only where partiality appears.** Keep plain `T[]` for total operations like `sum`. Strengthen to `NonEmpty<T>` only where the loose type forces a non-null assertion, a cast, or a "should never happen" throw.
- **Derive types from authoritative schemas.** Generate types from OpenAPI, GraphQL, protobuf, or SQL migrations instead of maintaining hand-written mirrors that drift.
- **Make matching exhaustive.** Adding a union variant must fail compilation wherever a case is missing.

## Boundary discipline and error classification

Validate once where untrusted data enters the system (HTTP requests, CLI flags, environment variables, webhooks, external APIs, database rows). Trust typed domain values inside the core.

- **Use a schema validation library at every boundary.** Parse raw input with Zod (TypeScript), Pydantic (Python), `validator` (Go), or the language's standard schema tool. Never replace a schema with a chain of hand-written `if`/`else` checks.
- **Keep pure core logic separate from the I/O shell.** Parsing, scoring, pricing, and state transitions stay pure functions. Network calls, clocks, and storage stay at the edges.
- **Sort every failure before choosing its type**, following [Scott Wlaschin's classification](https://fsharpforfunandprofit.com/posts/against-railway-oriented-programming/):
  - **Domain error.** An expected business outcome (declined card, invalid input, out of stock). Return it in the function's return type (`Result`, `Either`, or Go `error`) so callers must handle it.
  - **Panic.** A bug or broken invariant (missing required config, impossible state). Throw or panic, and catch only in one top-level boundary handler that logs and reports it. Never wrap a panic inside a `Result`.
  - **Infrastructure error.** A timeout, auth failure, or full disk. Return it as a domain error only if the caller can retry, fall back, or inform the user; otherwise let it panic.
  - **Absence.** When "not found" is the only non-value case, return an option or nullable value, not a `Result`.

## Root-cause debugging

Never paper over symptoms with defensive guards that silence crashes while leaving the bug intact.

- **Reproduce first.** If you cannot trigger the failure reliably, you cannot prove you fixed it.
- **Trace to the cause.** Keep asking why until you reach the broken invariant, not the line that happened to throw.
- **Fix the pattern, not one instance.** Search the codebase for the same bug shape and fix every occurrence.
- **Suspect state before code on restart bugs.** When behavior breaks after a restart, inspect stale config, caches, lockfiles, and serialized state before blaming the binary.
- **Instrument instead of guessing.** When stuck, add targeted logging or inspect the real payload rather than speculating.

## Idempotent concurrency

Design every mutation, job, and startup routine to converge on the right state if run twice or resumed after a crash.

- **Make operations convergent.** Reconcile existing state on startup, clean stale artifacts by content rather than creation order, and detect stale lockfiles by process liveness.
- **Separate shared state before serializing it.** Instructions and conventions are not concurrency control. Give concurrent actors separate files, keys, or branches and merge at read time. Reach for locks or compare-and-swap only when a single writer is a genuine invariant.

## Verification and deterministic levers

- **Verify the real artifact.** Never trust proxies, cached outputs, or "it compiles". Exercise the real path from input to output.
- **Sequence small verifiable units.** Land one checkable step at a time: failing test then fix, subtraction then reshape, scaffold then feature.
- **Build the lever.** For any non-trivial sweep, migration, or verification check, write a small deterministic script or codemod instead of doing repetitive edits by hand. A script runs the same way every time and gives reviewers an artifact they can rerun.
