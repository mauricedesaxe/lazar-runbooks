# Lazar runbooks

Plain Markdown engineering philosophy, technology defaults, and operational checklists.

No agent skill wrappers, no YAML frontmatter, no custom CLI tooling, and no repo pollution. Read these documents directly when starting a new project, adopting an existing codebase, or checking a pull request before it ships. A repository's own conventions and CI always win on its turf.

https://github.com/user-attachments/assets/c3516284-b0e7-445f-8d51-fd9942ac0a53

**Handbook video (2:15).** A narrated walkthrough of what the guides cover and when to open each, with captions on screen. [Download the video](media/lazar-runbooks-handbook.mp4?raw=true), view its [cover image](media/handbook-cover.png) or [read its captions (SRT)](media/lazar-runbooks-handbook.srt).

```mermaid
flowchart LR
    A["1. Start or adopt a repo"] --> B["checklists/new-project-kickoff.md"]
    B --> C["checklists/ci-and-delivery.md"]
    C --> D["Build with philosophy/ & defaults/"]
    D --> E["Verify with testing, migrations & UX checklists"]
    E --> F["Ship via batched CI & fix-forward"]
```

## How to use this repository

1. **Day one on a new or adopted project.** Open [checklists/new-project-kickoff.md](checklists/new-project-kickoff.md) and [checklists/ci-and-delivery.md](checklists/ci-and-delivery.md). Get GitHub Actions CI, strict linting, and preview deployments working before writing feature code.
2. **Design and architecture calls.** Check [philosophy/engineering-principles.md](philosophy/engineering-principles.md) and [defaults/stack-and-architecture.md](defaults/stack-and-architecture.md) before adding a service, queue, cache, or abstraction.
3. **Research, specs, and decisions.** Use [checklists/project-knowledge.md](checklists/project-knowledge.md) to choose where each one lives and to keep it searchable. [Lazar Library](https://github.com/mauricedesaxe/lazar-library) is one working implementation of that searchable library, though any tool that meets the checklist works. It is MIT + No Claude licensed (MITNC-1.0), and its search needs Gemini and TurboPuffer accounts.
4. **Writing and reviewing code.** Apply [philosophy/code-style.md](philosophy/code-style.md), the matching language guide under `defaults/languages/`, and [checklists/code-review.md](checklists/code-review.md).
5. **Before shipping.** Run through [checklists/testing-and-proof.md](checklists/testing-and-proof.md), [checklists/database-migrations.md](checklists/database-migrations.md), [checklists/ux-and-ui-audit.md](checklists/ux-and-ui-audit.md), and [checklists/observability.md](checklists/observability.md) as they apply.

## Index

### Philosophy

- [philosophy/engineering-principles.md](philosophy/engineering-principles.md). Simplicity, reader load, subtracting before adding, domain modeling, boundary validation, error vs panic separation, root-cause debugging, idempotent concurrency, and deterministic verification.
- [philosophy/code-style.md](philosophy/code-style.md). Jane Street-inspired defaults: types first, domain-organized folders, immutable values and pure core, functions over classes, exhaustive matching, max two positional arguments, deep modules, narrative order, named numeric constants, and strict comment discipline.

### Defaults

- [defaults/stack-and-architecture.md](defaults/stack-and-architecture.md). Monolith first, Postgres default, S3/R2 object storage, database-backed queues, realtime transport selection, progressive API resilience, React/TanStack/Astro frontend feel, and direct AI providers with cost tracking and evals.
- [defaults/languages/typescript.md](defaults/languages/typescript.md). TypeScript library defaults, constructive type modeling, strict Oxlint and readability rules, and Vitest/fast-check testing.
- [defaults/languages/python.md](defaults/languages/python.md). Python library defaults, Pydantic boundary parsing, frozen dataclasses, `returns` typed errors, Ruff/mypy strict profiles, and pytest/Hypothesis testing.
- [defaults/languages/go.md](defaults/languages/go.md). Go library defaults, `fp-go` v2 typed workflows, `sqlc`, `golangci-lint` enforcement, and `rapid` property testing.

### Checklists

- [checklists/ci-and-delivery.md](checklists/ci-and-delivery.md). Four-tier GitHub Actions CI, batching pull requests, carrying passing checks across clean rebases, coalescing post-merge runs with a last-known-good checkpoint, fix-forward recovery, per-PR preview deployments, and limiting compute through CI slots instead of task caps.
- [checklists/new-project-kickoff.md](checklists/new-project-kickoff.md). Day-one bootstrap checklist connecting CI, preview deploys, strict linting, Postgres, and wide-event logging.
- [checklists/testing-and-proof.md](checklists/testing-and-proof.md). Real end-to-end proof, fewer longer workflow tests, property tests verified by deliberate mutation break-checks, and rules against weakened tests.
- [checklists/database-migrations.md](checklists/database-migrations.md). Forward-only migrations, expand-and-contract for live systems, Postgres lock safety, real-engine CI tests, and request-replay diffs.
- [checklists/writing-and-communication.md](checklists/writing-and-communication.md). Plain active voice, conclusion first, removing AI writing tells, and placing diagrams near the top of technical explainers.
- [checklists/ux-and-ui-audit.md](checklists/ux-and-ui-audit.md). Visual hierarchy, cognitive fit heuristics, accessibility floor, and UI decision-clarity checks.
- [checklists/observability.md](checklists/observability.md). One wide event per request per service, W3C Trace Context, safe field allowlists, and tail sampling after outcomes.
- [checklists/code-review.md](checklists/code-review.md). Cross-model adversarial review rubric, round-capped triage, atomic pull requests, and clean linear Git history.
- [checklists/proof-videos.md](checklists/proof-videos.md). Narrated browser proof recording standards: human cursor pace, click rings, synchronized captions, and clean window framing.
- [checklists/investigation-and-archaeology.md](checklists/investigation-and-archaeology.md). Tracing why code works a given way using git history, PR threads, and explicit confidence calibration.
- [checklists/project-knowledge.md](checklists/project-knowledge.md). One home for each piece of project knowledge: evidence in a searchable library, commitments in Git, pointers instead of copies, decision records, honest offline behavior, and blind retrieval tests.

## License

MIT + No Claude License (MITNC-1.0). See [LICENSE](LICENSE). Third-party upstream copyright notices are preserved in [NOTICE](NOTICE). External thinkers and primary sources are credited inline in each document.
