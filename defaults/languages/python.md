# Python defaults

These defaults ground [philosophy/code-style.md](../../philosophy/code-style.md) and [philosophy/engineering-principles.md](../../philosophy/engineering-principles.md) in Python.

## Library defaults

- **Package management:** `uv` with committed `uv.lock` and cooldown pinning (`--exclude-newer '7 days'`).
- **Web apps:** Django (paired with Inertia.js and React when building interactive UIs).
- **Validation and config:** Pydantic (`model_validate`, `model_validate_json`, `TypeAdapter`) and `pydantic-settings`.
- **Typed failures:** `returns` (`Result[T, E]`, `IOResult`, `FutureResult`).
- **Logging:** `structlog` (structured JSON wide events).
- **Tests:** `pytest`, `inline-snapshot`, and `Hypothesis` for property-based testing.

## Core idioms

- **Brand mixable primitives with `NewType`** (`UserId = NewType("UserId", str)`, `Cents = NewType("Cents", int)`).
- **Model tagged unions as frozen slotted dataclasses** with `Literal` discriminants, and match exhaustively with `typing.assert_never`:

```python
from dataclasses import dataclass
from typing import Literal, assert_never


@dataclass(frozen=True, slots=True)
class Loading:
    kind: Literal["loading"] = "loading"


@dataclass(frozen=True, slots=True)
class Ready:
    diff: str
    kind: Literal["ready"] = "ready"


DiffState = Loading | Ready


def label(state: DiffState) -> str:
    match state:
        case Loading():
            return "loading"
        case Ready(diff=diff):
            return diff
        case _:
            assert_never(state)
```

- **Immutable values.** Use `frozen=True` on dataclasses and Pydantic domain models. Prefer `tuple` and `frozenset` for owned collections, and `Sequence`/`Mapping` in parameter types. Build updated copies with `dataclasses.replace` or `model_copy(update=...)`. Never use mutable default arguments.
- **Typed failures.** Return `returns.result.Result[T, E]` for expected domain errors and recoverable infrastructure errors, `T | None` for simple absence, and let bugs/broken invariants raise as panics to the process edge. Translate only named library exceptions at the boundary; never wrap broad `except Exception` catches into a `Result`.
- **Max two positional arguments.** Allow at most two fixed positional parameters after `self`/`cls`. Put a bare `*` before additional parameters, and make every boolean parameter keyword-only (`def render(page: Page, *, include_drafts: bool) -> str`).
- **Narrative order.** Because Python resolves function names at call time, place public entry points at the top of a module and callees below them in call order.

## Strict linting and type checking

Wire both Ruff and strict mypy (plus basedpyright where used) into `pyproject.toml` and CI. Enable `returns.contrib.mypy.returns_plugin`, `pydantic.mypy` (`init_typed`, `init_forbid_extra`), and `mypy_django_plugin.main` when those libraries are present.

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
preview = true
explicit-preview-rules = true
select = [
    "E", "F", "I", "UP", "B", "SIM", "RET", "S", "RUF", "ANN", "ASYNC",
    "BLE", "PGH", "TID251", "TRY201", "TRY203", "TRY300", "TRY301", "TRY401",
    "FBT", "PLR0917", "C901",
]
ignore = ["E501", "UP040"]

[tool.ruff.lint.pylint]
max-positional-args = 2

[tool.ruff.lint.per-file-ignores]
"**/tests/**" = ["S101", "E402"]
"**/test_*.py" = ["S101", "E402"]

[tool.mypy]
strict = true
disallow_any_explicit = true
disallow_any_unimported = true
enable_error_code = ["exhaustive-match", "ignore-without-code", "unused-awaitable"]
```

Never silence security or correctness rules blindly. Allow `# noqa: S603  # reason` only for subprocess calls with validated `argv` lists.

## Testing idioms

- Use `inline-snapshot` (`pytest --inline-snapshot=create`) for structured outputs and review generated snapshots like code.
- Use Hypothesis (`@given(...)`) for parsers, serializers, and state machines. Pin shrunk falsifying cases with `@example(...)` when replaying against a broken implementation, and keep `.hypothesis/` in `.gitignore`:

```python
from hypothesis import given


@given(orders())
def test_decode_reads_back_every_encoded_order(order: Order) -> None:
    assert decode(encode(order)) == order
```
