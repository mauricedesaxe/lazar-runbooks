# Code review and Git history

Code review exists to catch correctness bugs, missed intent, and architectural mistakes that automated linters cannot see. It should not burn hours debating style nits that a formatter or linter already owns.

## Cross-model adversarial review

When using AI reviewers, pick a strong model from a **different provider** than the model that authored the code, running read-only against the exact commit diff and approved scope.

Focus every review strictly on four categories:

1. **Correctness.** Wrong behavior, lost or corrupted data, concurrency races (must name both actors), swallowed errors, security or authorization holes, untested failure paths, or weakened tests.
2. **Intent.** The change misses a stated requirement or adds unrequested behavior. Prompt or instruction edits count as behavior, not docs: flag wording changes that could cause an agent to act incorrectly.
3. **Architecture.** Policy in the wrong owner, unnecessary layers or pass-through abstractions, or duplicated logic where an existing module fits.
4. **Proof.** Missing or broken verification evidence for the claims in the pull request.

Drop pure style, formatting, and naming nits from manual review whenever automated linters already enforce the repository's rules.

## Triage and round caps

Unlimited polish rounds create diminishing returns and self-feeding refactors. Cap review cadence strictly:

- **Rounds 1 and 2:** Correctness and meaningful polish both block.
- **Rounds 3 to 5:** Only correctness blocks. Style, wording, and minor refactoring suggestions become optional. Stop as soon as a round is clean.
- **Unchanged code carries its pass.** If a clean round already passed the exact branch diff (verified by comparing the merge-base interdiff), a clean rebase or metadata commit does not reopen polish findings.

Sort every finding into four explicit buckets:

- **Act on.** Real correctness bugs, security/auth issues, weakened tests, broken CI, or high-value round 1-2 improvements. Fix or provide a concrete technical rebuttal.
- **Consider.** Valid design tradeoffs or product-behavior questions that require the owner's decision before changing scope.
- **Noted.** Low-impact observations worth remembering for future work, not blocking this PR.
- **Dismissed.** False positives, pre-existing issues untouched by the diff, hypothetical edge cases without a real trigger, or duplicates of earlier dismissed findings. Record a one-line reason so later rounds do not re-raise them.

Two mandatory checks before marking a finding as blocking correctness:
- **Did this change introduce or newly expose the bug?** Pre-existing issues untouched by the branch belong in a follow-up, not as a merge blocker.
- **Where is authorization enforced?** Verify callers derive identity from trusted context before reaching internal helpers.

## Atomic pull requests and clean linear history

Keep pull requests small, focused, and easy to review:

- **Independent when truly independent; stacked when dependent; feature-flagged when incomplete.** Never ask for PR size waivers: split oversized work into a small foundation PR (types, tested helper, refactor) and stack the feature PR on top.
- **One logical change per commit, linear history, no merge commits.**
- **Fold fixups before pushing.** Use `git commit --fixup=<sha>` and `git rebase --autosquash <base>` to fold review fixes, tests, and formatting into the commits they belong to instead of leaving a trail of `WIP`, `fix lint`, or `address review feedback` commits.
- **Never push `--force`.** Use `--force-with-lease` on feature branches after a history cleanup, and never rewrite or force-push the default branch.
- **Conventional commit subjects.** Use `type(scope): summary` or `type: summary` (`feat`, `fix`, `chore`, `test`, `refactor`, `docs`, `perf`), with `!` or `BREAKING CHANGE` when warranted. Never add AI `Co-Authored-By` trailers.

Exception: on high-throughput repos that deliver via automated merge batches that squash each branch, avoid rewriting history purely for aesthetics between batch runs so you do not invalidate passing checks needlessly.

## Code review checklist

- [ ] Reviewer ran read-only against the exact head diff, using a different model provider when AI-assisted.
- [ ] Every correctness, security, and weakened-test finding is resolved.
- [ ] Review rounds stopped once clean; polish did not block past round 2.
- [ ] Branch history is linear, atomic, free of WIP/fixup commits, and uses conventional subjects.
- [ ] PR is independent, properly stacked on its parent branch, or safely behind a feature flag.
