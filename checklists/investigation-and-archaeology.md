# Investigation and archaeology

Before modifying or deleting surprising code, understand both **how** it works today and **why** it was built that way. Code tells you what runs right now; it almost never tells you what incident, customer constraint, or rejected alternative produced it.

## Epistemic posture

Historical engineering records are fragmentary. Tickets go stale, chat threads vanish, commit messages gloss over last-minute pivots, and original authors leave. Operate like a careful investigator:

- **Evidence before narrative.** Gather the raw artifacts first, then see what story they actually support. Never invent a plausible theory and hunt for quotes to confirm it.
- **Cite every claim.** Tie every statement about intent to a specific commit SHA, PR number, issue ID, ADR, or dashboard link so a reader can verify it in under a minute. Uncited claims must be explicitly labeled as inference.
- **Calibrate confidence honestly.** Reserve "because" for explicit, direct evidence. Use "appears to" or "evidence suggests" when inferring from indirect clues.
- **Surface contradictions.** When two sources disagree (for example a PRD says X while the merged PR did Y), show both instead of smoothing them over.
- **Report null results.** Searching an issue tracker or incident log and finding nothing is itself useful evidence: it tells you the decision was probably made informally or never ticketed.
- **Beware rationalization and recency bias.** Code that looks logical today may exist for a constraint that no longer applies. Trace back past the most recent refactor to the commit that actually introduced the behavior.
- **Treat user hypotheses neutrally.** If someone asks "I assume this is for performance?", test that hypothesis against the record instead of confirming it out of politeness.

## Step 1: anchor in source control

Always start with git history and pull requests before searching external tools. Source control is the most trustworthy source because it binds discussion directly to the exact diff that shipped.

```sh
# Find who last touched the target lines
git blame -L <start>,<end> <file>

# Trace full file history with patches across renames
git log --follow -p -- <file>

# Inspect recent commits and PR numbers
git log --oneline -20 -- <file>

# Read full commit message and linked PR discussion
git log -1 --format=%B <sha>
gh pr view <number> --json title,body,author,createdAt,mergedAt,comments,reviews
```

Record the seed anchor: exact file paths, symbol names, introducing commit SHAs, PR numbers, and any referenced issue IDs.

## Step 2: check the seven evidence categories

Choose only the categories relevant to the question, and list any unchecked categories as gaps:

1. **Source control:** commits, PR descriptions, review threads, inline comments, and test names encoding motivating edge cases.
2. **Issue tracker:** tickets, parent epics, customer labels, compliance deadlines, and scope pivots.
3. **Long-form docs:** ADRs, RFCs, design docs, PRDs, and postmortem action items.
4. **Team chat:** real-time incident deliberations and quick Q&A that never reached a doc.
5. **Infrastructure observability:** monitor thresholds, metric spikes right before a merge, and alert timelines (strongest for timeouts, retries, rate limits, and circuit breakers).
6. **Error tracking:** stack traces and first-seen/last-seen windows bracketing a defensive fix (strongest for catch blocks and null guards).
7. **Product analytics:** feature ramp curves and pre-ship data distributions explaining magic thresholds (for example a payload cap matching p99 upload size).

## Step 3: convert findings into change constraints

When an investigation precedes a refactor or feature change, end with an explicit four-part handoff so the implementation preserves real invariants without keeping obsolete workarounds:

- **Preserve:** Behaviors and invariants backed by active requirements or live incidents.
- **Change:** Target behavior that is safe to update or simplify.
- **Avoid:** Known traps, rejected alternatives, or past regressions documented in history.
- **Risk:** Open unknowns where historical evidence was thin or missing, and how you will verify them safely.

Save what you found so the next reader does not repeat the search. [checklists/project-knowledge.md](project-knowledge.md) says where evidence and recovered decisions go, and how to record a reason nobody can find.
