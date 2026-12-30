# Code style

These defaults adapt Jane Street's engineering style to TypeScript, Python, and Go. They are principles, not rigid syntax: native language and framework idioms win wherever they express the same idea more clearly.

For language-specific syntax, libraries, and linter profiles, see [defaults/languages/typescript.md](../defaults/languages/typescript.md), [defaults/languages/python.md](../defaults/languages/python.md), and [defaults/languages/go.md](../defaults/languages/go.md).

## Types first

Get the types right before writing logic, and most control flow disappears.

- **Tagged unions over boolean bags.** Model distinct states explicitly, including the two zeros: "genuinely empty" and "failed to load" are separate states.
- **Brand values that could be swapped.** Distinct IDs (`UserId`, `OrderId`) and units (`Seconds`, `Milliseconds`, `Cents`) should not be assignable to each other.
- **Value types cannot lie.** Serialize timestamps as ISO-8601 with an explicit offset and store zone-aware instants. Never represent money as a floating-point number where arithmetic matters: use integer minor units or a decimal type (`numeric` in Postgres).
- **Parse once at the boundary.** Never sprinkle defensive casts or `any` deep inside business logic.

## Organize by business domain

Inside one deployable, group files by business domain (`billing/`, `orders/`, `auth/`), not by technical layer (`controllers/`, `services/`, `repositories/`). Keep a domain type's parser, validation, transforms, and formatting together so a reader learns the concept in one place without hopping folders.

## Immutable values and pure core

- **Treat values as immutable.** Return a new value instead of mutating an existing object or parameter.
- **Keep logic in pure functions.** Pure functions take values and return values with no hidden dependencies or side effects.
- **Push effects to a thin shell.** Network I/O, databases, clocks, and environment reads live at the edges and call into the pure core.
- **Make data flow explicit.** Pass dependencies as parameters; avoid hidden module globals and out-parameters.

## Functions over classes

Prefer plain functions and `createX(options)` factories returning closures over class hierarchies and inheritance. Reach for a class only when a framework contract explicitly requires one.

## Exhaustive matching

Every `switch` or `match` over a finite union must handle every variant without a catch-all default that silently swallows future additions. Adding a new variant must produce a compile-time error at every unhandled branch (`never` check in TypeScript, `assert_never` in Python, `exhaustive` / `gochecksumtype` in Go).

## Maximum two positional parameters

Allow at most two fixed positional parameters (excluding a method receiver). Beyond two parameters, or whenever two adjacent parameters share the same type, require named arguments:

- TypeScript: a single typed options object.
- Python: keyword-only arguments after `*` (always keyword-only for booleans).
- Go: a named options struct.

Keep framework-required signatures as explicit, reviewed exceptions.

## Deep modules and locality

Following John Ousterhout's [*A Philosophy of Software Design*](https://web.stanford.edu/~ouster/cgi-bin/book.php) and [Locality of Behaviour](https://htmx.org/essays/locality-of-behaviour/):

- **Hide complexity behind small honest interfaces.** Callers pay for interface complexity every time they call a module; implementation complexity is paid once.
- **The module with the knowledge owns the decision.** Callers state what they need instead of orchestrating another module's internal steps.
- **Delete pass-through wrappers.** If a wrapper adds no abstraction or invariant, inline it.
- **Define errors out where possible.** Making an edge case a clean no-op without losing information beats forcing every caller to handle a special error.

## Narrative file order

Order each file like a story so the first screen explains what the file does:

1. Public entry point at the top.
2. Callees below their callers in call order, so scrolling down increases detail.
3. Shared low-level helpers with three or more callers at the bottom.
4. Inside functions, return early on guards so the happy path reads straight down without deep nesting.

## Name numeric constants

Do not leave unnamed runtime numeric literals other than `0`, `1`, and `-1` inside logic. Define a named constant, reuse an existing domain constant, or derive the count from the authoritative collection. Named constants document intent and prevent silent drift when a threshold changes.

## Comment discipline

Default to no comments. Code states *what*; comments, commit messages, and docs state *why*.

- **Keep a comment only as a decision record.** Valid reasons: a non-obvious invariant, an ordering requirement, a failure mode prevented, a unit, or a workaround for a named external bug.
- **Use doc comments for symbols.** Place symbol documentation in the language's doc format (`/** */`, docstrings, Go doc comments) so editors show it on hover.
- **Delete tautologies, excuses, and stale notes.** Never leave comments that restate the next line, justify a workaround instead of fixing the root cause, or reference deleted behavior or old review threads.
- **Encode constraint comments when possible.** Turn "do not remove" or "must stay in sync" comments into a type check, lint rule, or test, then delete the comment.
