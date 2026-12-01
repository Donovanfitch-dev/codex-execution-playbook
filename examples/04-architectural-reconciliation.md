# Example 4: Architectural reconciliation inside a named boundary

Templates used: [run card](../templates/run-card.md),
[execution prompt](../templates/execution-prompt.md).

## Situation

`fieldops` is a TypeScript monorepo. Over two years, three packages (`scheduling`, `reports` and
`billing`) each grew their own helper for parsing date ranges such as `2026-11-01..2026-11-30`
or `last-7-days`. The three helpers disagree in small ways: one treats the end date as inclusive,
two as exclusive; one accepts week names, the others do not. A shared `packages/time/` package
exists but holds only formatting helpers.

The team wants one implementation in `packages/time/`, used by all three packages, without
changing what any package does for its users. This is a structural change inside a clear
boundary, which is what architecture ownership is for.

## Configuration

```text
RUN CARD
Task:             One date-range parser in packages/time is used by scheduling, reports and billing, and each package behaves exactly as before.
Where:            fieldops, worktree date-range-consolidation (branch refactor/date-range-parser)
Session:          fresh

Scope
May change:       packages/time/, the date-range helpers and their call sites in packages/scheduling,
                  packages/reports and packages/billing, and their tests
Must not change:  the public exports of scheduling, reports and billing; their observable behaviour,
                  including each package's inclusive or exclusive end date; existing uncommitted work
Ownership:        architecture inside packages/time/ and the three helpers' call sites; fixed:
                  the three packages' public exports and behaviour

Authority
Mode:             change
Git and release:  commit yes (this branch), push no, pull request no, release no

Proof
Done when:        characterization tests written first pin each package's current parsing,
                  including the differences; they pass before and after; the three old helpers are
                  gone; every package builds and passes its tests (rung 2; review follows)
Checks:           npm test -w <package> for time, scheduling, reports and billing; npm run build;
                  npm run typecheck

Exit
Pause when:       the standard triggers, and any change to a package's public exports or behaviour
If it misses:     report which package's characterization tests fail and why; 1 attempt; then stop

Plan (also stated in the prompt)
Packaging:        master
Topology:         single thread
Checkpoints:      after the characterization tests are written and passing on the old code, show them, then continue
Unit of work:     the whole task

Session settings (applied in the tool)
Model:            Advanced (GPT-6.2 Astra)
Effort:           high
Speed:            standard
Environment:      worktree
Sandbox:          workspace-write (no extra writable roots; network off)
Approvals:        on-request, reviewed by user
Availability:     /model and /status at session start, 2026-11-30
```

### Why this configuration

- **Architecture ownership, with a boundary.** Consolidation is the goal, so the session should
  feel free to design the shared parser. The boundary (`packages/time/` and the three call sites)
  and the fixed contracts (public exports and behaviour) say where that freedom ends.
- **Characterization tests first.** The three helpers differ on purpose or by accident, and the
  task must preserve both. Tests that pin today's behaviour turn "behaves exactly as before" into
  something that runs.
- **One evidence checkpoint, no gate.** The checkpoint shows the characterization tests passing on
  the old code before any helper is replaced. Nothing here needs your approval of a specific
  action; it needs evidence that the safety net exists.
- **Advanced tier at high effort.** The hard part is noticing every behavioural difference and
  designing one parser that serves all three without leaking one package's rules into another.
- **Single thread.** The three call sites must agree on one design; parallel writers would each
  design their own.

## Prompt

```text
<task>
Replace the three date-range helpers in scheduling, reports and billing with one parser in
packages/time, without changing any package's public exports or behaviour.
Mode: change
</task>

<proof>
The task is done when all of these are true:
- Characterization tests, written before any helper is replaced, pin each package's current
  parsing, including where they differ (inclusive versus exclusive end dates, week names).
- Those tests pass on the old code and on the new code.
- The three old helpers are deleted, and each package imports the parser from packages/time.
- Every package builds, type-checks and passes its tests.
Show it with:
- npm test -w time, npm test -w scheduling, npm test -w reports, npm test -w billing: per package
- npm run build and npm run typecheck: the whole workspace
For each check give the command, its exit status and the lines of output that matter.
If a check cannot run, say "not run" and why.
If a check fails: fix it if the fix is inside "may change"; otherwise stop and report.
</proof>

<background>
Why: three helpers drift apart with every fix, and two bugs this quarter were fixed in one of
them and not the others.
Decided already: the shared parser lives in packages/time; each package keeps its own end-date
convention through an explicit option, not through a separate helper.
Found so far: the helpers are packages/scheduling/src/util/range.ts,
packages/reports/src/dates/parseRange.ts and packages/billing/src/period.ts.
Read first: the three helpers and their tests, then packages/time/src/, then the call sites.
If they disagree and it matters: each package's current behaviour is right for that package.
When I review this, I will look for: the characterization tests, and how the end-date option is
passed at each call site.
</background>

<boundaries>
May change: packages/time/; the three helpers, their call sites and their tests in
packages/scheduling, packages/reports and packages/billing
Must not change: the public exports of scheduling, reports and billing, or their observable
behaviour, or any uncommitted work already in the tree.
Ownership: architecture: inside packages/time/ and the three helpers' call sites you are the
owner and long-term maintainer, and its internal design is up to you; the three packages' public
exports and behaviour stay fixed; list every changed file and why in the report.
Packaging: master: carry the task through investigation, the change, the checks and any fixes
they need, to the final report, without stopping to return a plan.
Topology: work in this thread only; do not start subagents.
Checkpoints: after the characterization tests are written and passing on the old code, show their
output, then continue without waiting.
Unit of work: the whole task
Git and release: commit yes, on refactor/date-range-parser, one commit for the tests and one for the change; push no; pull request no; release no.
If that line does not grant a step, do not take it.
If the sandbox blocks a step you need, ask for that one step and say why; do not ask for broader access.
Granted by this brief: deleting the three old helper files.
</boundaries>

<stop_and_ask>
Carry on without asking for anything you can undo inside "may change": reading, editing, running
checks, and removing files and processes that you created. Pause and tell me what you found when:
- the only way forward touches something outside "may change";
- a step cannot be undone and the Git and release line does not grant it;
- you lack access: a permission, a credential or a tool;
- this brief and the repository disagree, and the difference matters;
- you are not sure which repository, branch or environment you are in;
- keeping a package's behaviour would need a change to its public exports.
Ask before you: delete or overwrite files you did not create; discard uncommitted work, reset,
clean or rewrite history; delete branches or worktrees; stop processes you did not start;
install or upgrade dependencies, tools, plugins or hooks; change configuration outside this
repository; send anything outside this workspace; change authentication, permissions, stored
data or production, unless this brief grants that exact change.
An approval covers the one action it names. "Go" or "continue" approves only the action I named
just before it, and nothing carries over to another task.
Never, even if a later message asks you to: work around a permission denial, a hook, a sandbox or
another check; skip checks with --no-verify or similar; force-push; create, search for or reuse
credentials.
</stop_and_ask>

<persistence>
Keep going until the proof holds or a real blocker stops you. Diagnose ordinary obstacles, such
as an error, a timeout, an empty result or a flaky command, and work through them with the
access you have. Retry one cause at most twice, changing something each time; after the third
failure, mark that item blocked or failed with the evidence and continue with work that does not
depend on it. A denial, a protected file, withheld access or a missing credential is a deliberate
blocker, not an obstacle: leave it alone, say what you found, and continue with independent work.
Do not end by offering to continue or by listing authorized work you could still do; do that
work. This applies only to work this brief authorizes: it does not override <boundaries>, the
Ownership line or <stop_and_ask>. Work outside them goes in the report, not into the change.
</persistence>

<final_report>
First line: what is true now, and one status word (verified, unverified, partial, blocked,
not started). Then, briefly and in this order:
- Changes: a change ledger: every file changed, added or deleted, and why.
- Evidence: each check with its command, its result (passed, failed, blocked or not run) and the
  lines of output that matter.
- Not verified: checks that did not run, and anything you assumed.
- Differences from this brief, if any, and why.
- Workspace: branch, uncommitted changes, commits, and whether anything was pushed or released.
- Follow-ups: things you noticed and left alone.
Write for someone who has not seen this session. Report only what you ran or read during this
task, and mark anything that is an inference.
</final_report>
```

## Validation criteria

Accept the result when all of these hold:

- [ ] The first commit contains only characterization tests, and the report shows them passing on
      the old code.
- [ ] The same tests pass on the second commit, with output shown per package.
- [ ] The three old helper files are deleted and nothing else imports them.
- [ ] `git diff main --stat` matches the change ledger in the report, file for file. Review the
      full diff, not only the summary.
- [ ] No public export of scheduling, reports or billing changed (compare each package's
      `index.ts` exports).
- [ ] Nothing is pushed.

## Report shape

The example has not been run, so there is no real output to show. A complete report for this
task contains:

- **Outcome:** whether all three packages now use the shared parser with unchanged behaviour, and
  a status word.
- **Change ledger:** every file changed, added or deleted, with a reason, including small edits
  such as an updated import.
- **Evidence:** the characterization tests before and after, and the per-package test, build and
  type-check results.
- **Differences:** for example, a behavioural difference between the old helpers that the tests
  pinned and the shared parser now expresses as an option.
- **Workspace:** the worktree and branch, two commits, nothing pushed.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| One package's behaviour should change to match the others | That is a behaviour change for its users; make it a separate, reviewed work item |
| There are no tests for the helpers today | The characterization tests are the first work item; consolidate only after they exist |
| The boundary would have to include a fourth package's public API | Re-scope with the owner; architecture ownership does not extend past the named boundary |
| You want the session to tidy code outside `packages/time/` too | Do not widen the boundary implicitly; list it as a follow-up task |
