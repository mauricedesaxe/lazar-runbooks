# Go defaults

These defaults ground [philosophy/code-style.md](../../philosophy/code-style.md) and [philosophy/engineering-principles.md](../../philosophy/engineering-principles.md) in Go.

Prefer the Go standard library first wherever no library default below applies (for example `net/http` with method/path routing patterns for HTTP servers and clients). Keep simple total calculations as ordinary Go functions, format with `gofmt`, and organize packages around business domains.

## Library defaults

- **Typed workflows and pipelines:** [`github.com/IBM/fp-go/v2`](https://github.com/IBM/fp-go) (`either`, `option`, `result`, `array`, `function`, `readerreaderioeither`) unless a repository standardizes on another typed-effect model.
- **Database access:** [`sqlc`](https://github.com/sqlc-dev/sqlc) to generate type-safe Go from SQL. Use `sqlx` only for dynamic queries `sqlc` cannot express.
- **Boundary validation:** `github.com/go-playground/validator/v10`.
- **Logging:** `log/slog` (structured JSON wide events).
- **CLIs:** `github.com/spf13/cobra`.
- **Job queues:** [River](https://riverqueue.com/) (Postgres-backed, transactional enqueue) once async jobs are needed.
- **Property-based tests:** `pgregory.net/rapid`.

## Core idioms

- **Named types and value semantics.** Define named types for mixable IDs and units. Prefer value receivers for immutable updates, and clone owned slices or maps before mutating because value copies still share backing arrays.
- **Max two positional parameters.** Excluding the receiver, move three or more parameters (or boolean flags) into a named options struct.
- **Closed domain error sums.** Declare domain error interfaces with a private marker method and `//sumtype:decl` so `gochecksumtype` enforces exhaustive switches. Lift child domain errors with `MapLeft`. Return standard `(T, error)` at Go interface boundaries with `%w` wrapping, and keep bugs as panics caught at the process edge.
- **Named functions in `fp-go` pipelines.** Compose sequential transforms with `F.Pipe*`, `F.Flow*`, and `F.Compose*` using named functions or methods as every step rather than inline anonymous `func(...)` literals. This keeps pipelines readable and makes stack traces clear.
- **Lazy I/O workflows with `ReaderReaderIOEither`.** Supply dependencies in the outer reader, `context.Context` in the inner reader, and defer actual I/O until invoked at the process boundary. Propagate `ctx` into every real subprocess, file, or network call.
- **Immutable lenses.** Write value-receiver lenses by hand for the fields a workflow binds, and verify in tests that setters do not mutate the original struct.

```go
func landPullRequest(initial Approval) Eff[Landed] {
	st := steps{initial: initial}
	lenses := makeLandingLenses()
	var empty landing
	return F.Pipe5(
		RRIOE.Do[Deps, context.Context, LandError](empty),
		RRIOE.Bind(lenses.Before.Set, st.readState),
		RRIOE.ChainFirst(requireOpen),
		RRIOE.Bind(lenses.Current.Set, st.checkMergeable),
		RRIOE.Bind(lenses.Mode.Set, st.selectMode),
		RRIOE.Chain(st.finish),
	)
}
```

## Linting and enforcement

Run `gofmt`, `go test ./...`, and [`golangci-lint`](https://golangci-lint.run/) in CI with `exhaustive`, `gochecksumtype`, `errorlint`, and `wrapcheck` enabled. Do not add legacy diagnostic exclusions to hide new findings.

## Property tests with `rapid`

```go
func TestDecodeReadsBackEveryEncodedOrder(t *testing.T) {
	rapid.Check(t, func(t *rapid.T) {
		order := drawOrder(t)
		if got := decode(encode(order)); !reflect.DeepEqual(got, order) {
			t.Fatalf("round trip changed the order: %v became %v", order, got)
		}
	})
}
```

When a property fails, `rapid` shrinks the input and writes a failfile under `testdata/rapid/`. Replay a single failure with `go test -v -run <Test> -rapid.failfile=<path> -rapid.checks=0 -rapid.v` (or `-rapid.seed=<seed>`), confirm the output actually prints draws without `ignoring fail file` or `no longer valid`, and keep `testdata/rapid/` in `.gitignore`.
