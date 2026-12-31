# Project knowledge

Every piece of project knowledge has one home. Evidence goes in a searchable library. Commitments that the code depends on go in Git. Pointers connect the two, and nobody maintains the same text twice.

This applies to games, websites, apps, and services alike. Research, specs, decisions, customer feedback, and story notes shape what gets built, and coding agents can only use what they can find.

```mermaid
flowchart LR
    L["Library: evidence<br/>research, competitors, benchmarks,<br/>feedback, unchosen ideas"]
    G["Git: commitments<br/>decisions, approved specs,<br/>canonical story, test-checked facts"]
    G -- "cites evidence by ID and version" --> L
    L -- "points to outcome by path and commit" --> G
```

## 1. Pick the one home

| Knowledge | Home | Why |
| --- | --- | --- |
| Research, competitor studies, engineering benchmarks, unchosen ideas | Library | It grows without limit, ages, and often helps more than one project. |
| Customer and tester feedback | Library | It arrives continuously and may hold personal details that must stay out of Git. |
| Settled decisions and their reasons | Git | They are reviewed with the code they govern and readable on every machine and CI runner. |
| Approved specs | Git | The spec and the code that meets it share a branch and a history. |
| Canonical story, characters, and world rules | Git | Scenes and tests depend on the exact version on the current branch. |
| Facts that a test checks | Git | The fact and its test must change in the same commit. |
| Progress logs and task reports | Task tracker | They describe the work, not the subject, and they bury research in search results. |

When unsure, ask whether the code would be wrong if this text changed. If yes, it belongs in Git. If it only informs a choice, it belongs in the library.

- [ ] Declare the Git paths in the repository's own instructions file (`AGENTS.md`, `CLAUDE.md`, or `CONTRIBUTING.md`). Name where decisions, specs, and any canonical story or fact files live, and how to reach the library.
- [ ] Keep files that already own a fact. Do not add a parallel folder to match another project's layout.
- [ ] Use a database or search service for the library, not a growing folder of Markdown. Word search over thousands of notes misses the ones that use different words.

## 2. Keep no double state

- [ ] **Link with pointers only.** A pointer holds a stable ID, a revision, and optionally a title and date. It never holds a pasted passage or a summary that could drift into a second answer.
  - A pointer to Git holds the repository, path, optional heading, and commit SHA.
  - A pointer to the library holds the note ID and version.
- [ ] **Move a finding when it becomes a commitment.** Write the commitment in Git, then cut the library note down to its sources, its negative results, and a pointer to the Git file.
- [ ] **Treat a search index as disposable.** An index may hold text from both homes if nobody edits it, it can be rebuilt from the originals, and a Git result returns a pointer. The reader then opens the file in their own checkout, because their branch may differ from the indexed one.
- [ ] **Check private pointers before publishing.** A public repository describes private evidence in general words and leaves out its ID, its location, and any names.

Git history, old note versions, and backups are not double state. They exist for recovery, and nobody reads them as the current answer.

## 3. Make the library searchable

Validate these fields on every write and reject a note that lacks one. Free-form tags drift into hundreds of near-duplicates.

| Field | Rule |
| --- | --- |
| `project` | One name from a registered list, with a shared value for work that spans projects. |
| `kind` | One of a short fixed list, such as `research`, `competitor`, `benchmark`, `feedback`, or `idea`. |
| `status` | One of a short fixed list, such as `current`, `unverified`, or `superseded`. |
| `date` | When the finding was true or the feedback was given. Listing and search must use this same date. |

[Lazar Library](https://github.com/mauricedesaxe/lazar-library) is one working implementation of the library and these fields, and any tool that follows this section works. Since [v0.5.0](https://github.com/mauricedesaxe/lazar-library/releases/tag/v0.5.0) a host can require `project`, `status`, and the effective date on every note as well as `kind`, and check `project` against a registered list. A host that sets none of these still requires only `kind`. It is MIT + No Claude licensed (MITNC-1.0), and its search needs Gemini and TurboPuffer accounts.

- [ ] Give every note a stable ID and a version that increases on each edit.
- [ ] Filter by all four fields together, and search by meaning as well as by words.
- [ ] Link the original source and say when it was read. Keep negative results, so nobody repeats a dead end.
- [ ] Search before researching. Update the existing note instead of adding another on the same question.
- [ ] Keep progress logs and task reports out of research. Link to the report where it already lives.

## 4. Record decisions that matter

Record a decision when it is costly to reverse or when future readers will ask why. Skip it when the code already makes the reason obvious or when changing it later is cheap. A handful of decisions people read beats an archive nobody opens.

Use one file per decision, with an ID that never changes, and these parts. The shape follows Michael Nygard's [architecture decision records](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

1. **Status:** `proposed`, `accepted`, or `superseded`, with the date it was decided.
2. **Answer:** what was decided, in the first sentence.
3. **Reason:** the constraint or evidence that settled it.
4. **Rejected options:** each real alternative and why it lost.
5. **Evidence:** pointers to library notes, benchmarks, or pull requests.
6. **Supersedes:** a link to the decision this one replaces, if any.

- [ ] **Write unknown reasons as unknown.** When recording an old choice whose reason nobody wrote down, say "Reason: unknown, not recorded at the time." Never invent a plausible one. [checklists/investigation-and-archaeology.md](investigation-and-archaeology.md) covers how to look first.
- [ ] **Supersede without rewriting history.** Write a new decision that links to the old one. In the same commit, change only the old decision's status to `superseded`. Its answer and reason stay as they were.
- [ ] **Store the link once.** Only the new decision holds the `Supersedes` link. Find the reverse direction by searching for the old ID.
- [ ] **Backfill lightly.** When adopting a project, record the few founding choices that still constrain work. Add others when a task touches them.

## 5. Fail honestly when a source is missing

- [ ] When the library is unreachable, return an error that says so. An empty list means "searched and found nothing" and must never mean "could not search".
- [ ] Say which homes were searched and which were not. "No decision in Git; the library was unreachable, so research is unchecked" is a usable answer.
- [ ] When an edited note is not indexed yet, still return the note and mark its index as stale. Do not let it disappear from results.
- [ ] Keep working from Git when offline. Commitments are in every checkout, and plain word search reaches them.
- [ ] Hold an unsaved finding visibly as pending and save it once the library returns. Do not commit it to Git as a stand-in.

## 6. Test that people and agents can find it

Questions written by the person who wrote the notes only prove that they remember their own wording. Use a blind set.

- [ ] Have someone who has not read the records write at least 15 questions from the kind of work the project does.
- [ ] Have a second person record the expected home and revision for each answer. Freeze both lists before tuning search.
- [ ] Cover current rules, superseded rules, unknown reasons, topics nobody decided, combined filters, renamed or deleted files, and an unreachable library.
- [ ] Set the pass bar beforehand. A sound default is 85% answered correctly with the right source, and zero cases where a superseded rule is shown as current.
- [ ] Edit one Git file and one library note, then confirm search reflects each change without a second edit.
- [ ] Read at least five real tasks finished after the standard was adopted. Check that each searched before deciding, cited what it used, and created no second copy. Good retrieval scores mean little if nobody searches.

When a check fails, fix the notes, fields, or search, then test with fresh questions. A question set used for tuning is no longer blind.

## Example

An invented app lets neighbors lend each other tools. Its team must choose how reminders reach borrowers.

The library holds the evidence:

```text
id: feedback-late-returns    version: 3
project: tool-lending    kind: feedback    status: current    date: 2031-03-04

Eleven of 14 borrowers who returned a tool late said they never opened the
reminder email. Source: return survey, questions 2 and 5.
Outcome: decisions/0007-text-reminders.md at commit 4e1c9a2
```

Git holds the commitment, in `decisions/0007-text-reminders.md`:

```text
0007: Send return reminders by text message

Status: accepted, 2031-03-09
Answer: Send one text message the evening before a tool is due.
Reason: Borrowers who return late mostly do not open email.
Rejected: A second email repeats the channel that failed. Push notifications
  reach only borrowers who installed the app.
Evidence: library note feedback-late-returns, version 3
Supersedes: 0003-email-reminders.md
```

The same commit changes the status of `0003-email-reminders.md` to `superseded` and nothing else in it. That older file says "Reason: unknown, not recorded at the time", and it keeps saying so.

An agent asked to add a second reminder searches first, finds 0007, and learns that email already failed. If the library is down, it still finds 0007 in its checkout and reports that the survey itself was not checked.
