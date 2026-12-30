# TypeScript defaults

These defaults ground [philosophy/code-style.md](../../philosophy/code-style.md) and [philosophy/engineering-principles.md](../../philosophy/engineering-principles.md) in TypeScript. Originally adapted from Lauren Tan's pstack TypeScript guidelines (MIT; see [NOTICE](../../NOTICE)).

Inspect existing repository libraries first and reuse established schema and Result conventions (Zod, Effect, or neverthrow) rather than mixing models. Keep pure business logic plain.

## Library defaults

- **Input validation and config:** Zod (`safeParse` over `process.env` once at startup). Use Effect Schema inside an Effect codebase.
- **Logging:** `pino` (structured JSON wide events; no `console.log` in shipped code).
- **Tests:** Vitest, Playwright for browser journeys, `testcontainers-node` for real Postgres seams, and `fast-check` for property-based tests.
- **CLIs:** `commander`.
- **Job queues:** Graphile Worker (`graphile-worker`) once async Postgres-backed jobs are needed.
- **Web apps:** React with TanStack (Query for server state, Router or Start for routing, Form, Table).

## Core type rules

- **Discriminated unions over boolean bags.** Give every variant a literal `kind` (or `type`) discriminant so illegal combinations cannot compile.
- **Constructive modeling.** Encode invariants in the shape: `type NonEmpty<T> = [T, ...T[]]`, `type Pairs<T> = [T, T][]`, or `{ start: Date; durationMs: number }` instead of comments and repeated length checks.
- **Simplest total type.** Keep `T[]` while operations stay total (`sum`). Strengthen to `NonEmpty<T>` only where loose types would force `!`, `as`, or an impossible-branch throw.
- **Branded primitives.** Brand mixable IDs and units with `& { readonly __brand: "UserId" }`. Validate once at creation and trust downstream.
- **`unknown` over `any`, no unvalidated `as` casts.** Follow the narrowing hierarchy: discriminant `switch` > `in` > `typeof`/`instanceof` > honest type guard (`isX`) > earned `as` only after full validation.
- **`satisfies` over `as`** to validate config/table shapes without widening literal types.
- **Exhaustive `switch`.** Every switch over a finite union ends with `const _exhaustive: never = value;` so adding a variant breaks compilation where unhandled.
- **Schema-derived types.** Derive from generated OpenAPI/GraphQL/SQL types with `Pick`, `Omit`, `ReturnType`, `Awaited`, and `typeof` instead of maintaining parallel interfaces.
- **Named signature types.** Declare object parameter and return types as named types before the function rather than inline anonymous object types.
- **Immutable values.** Mark fields and array parameters `readonly`, use `as const` for literal tables, return new objects with spread, and never mutate parameters.
- **Max two positional parameters.** Use one typed options object for three or more parameters.
- **Named numeric constants.** No unnamed runtime numeric literals other than `0`, `1`, and `-1` outside `const` declarations or enums.
- **No nested ternaries.** Use explicit branches or named intermediates.
- **Top-level `function` declarations** so callers can sit above callees in narrative order.

```ts
type OrderId = string & { readonly __brand: "OrderId" };

type OrderState =
  | { readonly kind: "draft"; readonly id: OrderId }
  | { readonly kind: "paid"; readonly id: OrderId; readonly paidAt: Date }
  | { readonly kind: "cancelled"; readonly id: OrderId; readonly reason: string };

function formatOrderStatus(state: OrderState): string {
  switch (state.kind) {
    case "draft":
      return "Draft";
    case "paid":
      return `Paid at ${state.paidAt.toISOString()}`;
    case "cancelled":
      return `Cancelled: ${state.reason}`;
    default: {
      const _exhaustive: never = state;
      return _exhaustive;
    }
  }
}
```

## Linting and formatting

Run `tsc --noEmit`, Oxlint (with `@stylistic/eslint-plugin` for blank lines between top-level declarations), and Prettier in CI.

```json
{
  "jsPlugins": ["@stylistic/eslint-plugin"],
  "rules": {
    "@stylistic/padding-line-between-statements": [
      "error",
      {
        "blankLine": "always",
        "prev": "*",
        "next": {
          "selector": "Program > :matches(VariableDeclaration, FunctionDeclaration, ClassDeclaration, TSTypeAliasDeclaration, TSInterfaceDeclaration, ExportNamedDeclaration, ExportDefaultDeclaration, ExportAllDeclaration)"
        }
      },
      {
        "blankLine": "any",
        "prev": "singleline-const",
        "next": "singleline-const"
      }
    ]
  }
}
```

## Testing idioms

- **Inline snapshots** in Vitest (`expect(summarize(orders)).toMatchInlineSnapshot()`) for structured transformations so diffs show exact outputs.
- **Property tests with `fast-check`** for parsers, serializers, and state machines. Replay any failure with `{ seed, path }` (and `replayPath` for `fc.commands`) against a deliberately broken copy before restoring the fix:

```ts
test("decode reads back every encoded order", () => {
  fc.assert(
    fc.property(orderArbitrary, (order) => {
      expect(decode(encode(order))).toEqual(order);
    }),
  );
});
```
