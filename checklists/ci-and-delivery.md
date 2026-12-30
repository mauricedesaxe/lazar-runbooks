# CI and delivery

Set up GitHub Actions CI and preview deployments on day one of every new or adopted project. This is one of the biggest productivity unlocks in software delivery. Keep the pipeline architecture simple, rely on standard GitHub Actions workflows instead of bespoke local orchestrators, and run each check at the right stage so machines stay responsive at agent throughput.

This playbook builds on [Kun Chen](https://x.com/kunchenguid)'s four-tier CI model and batching guidance, refined by high-throughput delivery lessons across web, Python, and C++ codebases.

```mermaid
flowchart LR
    T1["Tier 1: PR Rules<br/>Format, lint, compile<br/>Pre-commit & PR"] --> T2["Tier 2: PR Scope<br/>Touched tests only<br/>Fixed <=5 min budget"]
    T2 --> B["Batch Window<br/>8 to 10 PRs<br/>Carry clean rebase passes"]
    B --> T3["Tier 3: Main Batch<br/>Full suite, visual proof<br/>Coalesced run + LKG tag"]
    T3 --> T4["Tier 4: Release<br/>Feature flags, telemetry<br/>Phased rollout from LKG"]
```

## Core operating rules

- **Day-one setup.** Wire GitHub Actions CI and per-PR preview deployments before feature work begins.
- **Limit compute at the CI layer, never by capping tasks.** Do not throttle how many tasks or branches can be open at once. Bound machine load with GitHub Actions runner slots, concurrency groups, and a dedicated heavy-run queue instead.
- **Buying faster CI or more minutes is a losing battle.** When agents merge tens or hundreds of pull requests a day, running the entire test suite on every PR push melts runners and stalls merges on rebase thrash. Separate validation into four tiers instead.
- **Prefer deterministic selection.** Select touched tests and batch members deterministically from changed paths and dependency graphs, not by asking an LLM to guess.

## The four validation tiers

Every check answers one of four distinct questions. Never run Tier 3 or Tier 4 checks on every individual PR push.

| Tier | Question it answers | What runs | When it runs | Failure policy |
| --- | --- | --- | --- | --- |
| 1. PR rules | Does the code follow our rules? | Formatting, static lint, type checking, compilation, commit message format | Pre-commit hook and every PR | Blocks merge |
| 2. PR scope | Does this change work? | Only tests edited by or directly relevant to changed files | Every PR, under a hard 5-minute budget | Blocks merge |
| 3. Main batch | Does everything on `main` work together? | Full test suite, integration builds, shared visual proof captures | Merge queue batch or coalesced post-merge run | Fix forward on a new branch; advance LKG tag only on green |
| 4. Release | Is the product ready for real traffic? | Feature gates, error-rate telemetry, phased rollout (for example 5% then 25% then 100%) | Production release from LKG commits only | Halt rollout or flip kill switch |

### Tier 1 and Tier 2: keep PR checks fast

- Enforce a hard 5-minute wall-clock budget for Tier 1 + Tier 2 combined.
- Treat budget violations as real bugs. Whenever PR checks drift past 5 minutes, stop and optimize caching, test sharding, or dependency preparation until they return under the threshold.
- Keep lint and compile checks strict. High-signal linting catches real defects before code ever reaches review.
- Run deterministic checks only. Probes that depend on flaky third-party networks or manual state do not belong on the PR gate.

### Tier 3: batching, coalescing, and last-known-good (LKG)

Running a full suite once per single PR does not scale. Running it once per batch of 8 to 10 merged changes drops heavy CI compute by roughly an order of magnitude while still catching interaction bugs between changes.

- **Batch 8 to 10 changes per merge window.** Merging batches of one causes `main` to move every few minutes, triggering constant rebases, merge conflicts, and repeated CI runs. Configure a deliberate batch wait window (for example 30 to 60 minutes during high throughput) so changes group together before heavy checks run.
- **Carry passing checks across clean rebases.** When `main` advances and a PR rebases cleanly with zero conflicts and zero edits to its own diff, do not re-run identical lint and review passes. Re-run checks whenever a conflict resolution or code edit changes the branch.
- **Coalesce post-merge runs (latest-wins).** On `main`, use GitHub Actions `concurrency` groups with `cancel-in-progress: true` for expensive build and test workflows so stale intermediate commits do not starve newer ones, while recording exact pass/fail status per commit.
- **Record a Last-Known-Good (LKG) checkpoint.** Maintain a moving `lkg` git tag or status record pointing to the newest `main` commit that passed the full Tier 3 suite. Cut releases only from LKG commits.
- **Fix forward when `main` breaks.** Accept that `main` will occasionally turn red after a fast merge. That is expected and often surfaces adjacent bugs loudly. Fix the breakage forward on a new branch instead of freezing the whole team or reverting blindly, and never release past the last LKG commit until `main` is green again.

### Tier 4: release safely from LKG

- Treat any commit passing Tier 3 as a release candidate, not an automatic 100% rollout.
- Gate risky behavior behind feature flags and kill switches.
- Roll out progressively (for example 5% of traffic first) and advance only when error tracking and wide-event telemetry look healthy.

## Avoiding rebase and merge-conflict thrash

High-frequency merging exposes structural bottlenecks that rarely show up at one PR per day:

- **Eliminate append-only shared files.** If half of all PRs edit the same `README.md`, `CHANGELOG.md`, or monolithic registry file, almost every batch will hit merge conflicts. Split entries into one small file per change or generate combined views in CI.
- **Mark generated files in `.gitattributes`.** Tag machine-generated files with `linguist-generated=true` so diffs stay readable and batch tooling can handle them cleanly.
- **Share visual proof after merge when fixing forward.** For fast-moving visual or game projects that fix forward, merge on green Actions checks and run one combined visual capture pass per batch on `main`, rather than recording a separate video for every PR. For projects with strict pre-merge review gates, capture visual proof on the per-PR preview deployment before merge.

## Per-PR preview deployments

Every web application should deploy a live preview environment per pull request whenever the hosting platform supports it without heavy setup or data cost.

- Preview deploys let reviewers, QA runs, and UX audits exercise the real built application without local environment drift.
- Tear down preview environments automatically when the pull request closes or merges.
- Never point preview deployments at production databases or production secrets.

## Self-hosted runners and slot isolation

When a repository needs self-hosted GitHub Actions runners (for example GPU builds, large C++ toolchains, or heavy test suites):

- Isolate runner slots per repository with separate working directories and service units so two projects never collide.
- Enforce per-slot CPU and memory limits at the OS service layer (for example systemd `MemoryMax` and `CPUQuota`) so a runaway build cannot starve the host.
- Separate light PR slots (Tier 1 and Tier 2) from the heavy-run lane (Tier 3 full suites) so post-merge builds never block fast PR feedback.
- Persist shared read-heavy caches (such as package stores or LFS objects) across jobs, while cleaning per-job scratch directories on every exit.

## Pre-ship CI checklist

- [ ] Tier 1 (format, lint, type-check, compile) runs automatically on every PR.
- [ ] Tier 2 runs only touched/relevant deterministic tests and finishes under 5 minutes.
- [ ] Tier 3 runs the full suite in a merge batch or coalesced post-merge workflow and updates an LKG checkpoint.
- [ ] Per-PR preview deployments work automatically for web apps and clean up on close.
- [ ] Generated files are marked `linguist-generated=true` and append-only conflict hotspots are split.
- [ ] Compute is bounded by CI runner slots and concurrency groups, not by artificial caps on open tasks.
- [ ] Red CI is fixed immediately; no one learns to ignore a broken check.
