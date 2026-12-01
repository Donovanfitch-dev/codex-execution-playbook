# Example 7: Session continuation for long-running work

Templates used: [run card](../templates/run-card.md),
[execution prompt](../templates/execution-prompt.md),
[handoff note](../templates/handoff-note.md).

## Situation

`analytics-api` is a Python service whose 140 test modules still use `unittest`-style classes.
The team is moving them to plain `pytest` functions and fixtures so they can use parametrization
and shared fixtures. Each module converts on its own, and the suite must stay green after every
module. The work is mechanical but long: more than one sitting.

It is one work item, so it runs as one master brief. At the end of the first day the session
writes a handoff note, and the next morning a **fresh** chat continues from that note, rather than
resuming or forking the first one.

## Configuration

```text
RUN CARD
Task:             All 140 test modules use pytest functions and fixtures; the suite passes with the same test count.
Where:            analytics-api, worktree pytest-migration (branch chore/pytest-migration)
Session:          fresh on day 1; from a handoff note on day 2

Scope
May change:       tests/, conftest.py files, pytest.ini
Must not change:  application code under src/, what each test asserts, CI configuration,
                  existing uncommitted work
Ownership:        maintenance

Authority
Mode:             change
Git and release:  commit yes (this branch), push no, pull request no, release no

Proof
Done when:        every module is converted; pytest -q passes; the collected test count equals the
                  count before the migration; no unittest.TestCase subclasses remain (rung 2)
Checks:           pytest -q tests/<module>.py per module; pytest -q --collect-only | tail -1 at
                  start and end; grep -rn "unittest.TestCase" tests/

Exit
Pause when:       the standard triggers, and any module whose conversion would change what it asserts
If it misses:     mark the module blocked with evidence and continue with the next; no whole-run retry
                  without a corrected brief

Plan (also stated in the prompt)
Packaging:        master
Topology:         single thread
Checkpoints:      none
Unit of work:     each test module, checked by running that module

Session settings (applied in the tool)
Model:            Everyday (GPT-6.2 Sol)
Effort:           medium
Speed:            standard
Environment:      worktree
Sandbox:          workspace-write (no extra writable roots; network off)
Approvals:        on-request, reviewed by user
Availability:     /model and /status at session start, 2026-11-30
```

### Why this configuration

- **Everyday tier at medium, chosen by difficulty, not duration.** Each conversion is
  well specified and its own tests check it. A long task is not a reason to move up a tier.
- **The persistence block matters here.** On long agentic work at lower effort a model is more
  likely to stop early, listing what is left or stopping at the first flaky test. The block keeps
  it moving through ordinary obstacles while `<stop_and_ask>` keeps the boundaries.
- **One module at a time.** The modules are alike and independent, each has its own check, and the
  report should point at the ones that failed.
- **A handoff note and a fresh chat, not resume or fork.** Resuming the first chat would carry a
  day of context, much of it about modules already done. A fork would carry the same transcript.
  The note carries only what the next session needs, and it states the authority explicitly.
- **No subagents.** The work could be split across parallel writers, but the team wants one
  reviewable branch with one commit per module, and the time saved does not justify reconciling
  parallel worktrees.

## Prompt

Day 1, in a fresh chat:

```text
<task>
Convert the unittest-style test modules under tests/ to pytest functions and fixtures, one
module at a time, keeping every assertion and the total test count unchanged.
Mode: change
</task>

<proof>
The task is done when all of these are true:
- Every module under tests/ is converted, and no unittest.TestCase subclasses remain.
- Each converted module passes on its own.
- pytest -q passes for the whole suite.
- The collected test count at the end equals the count at the start.
Show it with:
- pytest -q --collect-only | tail -1: the test count, before you start and at the end
- pytest -q tests/<module>.py: each module after its conversion
- pytest -q: the whole suite at the end
- grep -rn "unittest.TestCase" tests/: no matches at the end
For each check give the command, its exit status and the lines of output that matter.
If a check cannot run, say "not run" and why.
If a check fails: fix it within the module if the fix keeps every assertion; otherwise mark the
module blocked with the evidence and continue with the next one.
</proof>

<background>
Why: the team wants parametrized tests and shared fixtures; the class-based tests block both.
Decided already: setUp and tearDown become fixtures in the nearest conftest.py; self.assert*
calls become plain assert statements; no test is renamed, merged or removed.
Found so far: modules are independent; a few share helpers through tests/support/.
Read first: pytest.ini, tests/conftest.py, tests/support/, then the modules in alphabetical order.
If they disagree and it matters: keep what the test asserts, and pause if that is unclear.
When I review this, I will look for: the before and after test counts, and assertions that
changed meaning.
</background>

<boundaries>
May change: tests/, conftest.py files, pytest.ini
Must not change: application code under src/, what each test asserts, CI configuration, or any
uncommitted work already in the tree.
Ownership: maintenance: make the smallest change that meets the proof, and keep the existing
structure; if you notice something else worth fixing, list it in the report instead of fixing it.
Packaging: master: carry the task through investigation, the change, the checks and any fixes
they need, to the final report, without stopping to return a plan.
Topology: work in this thread only; do not start subagents.
Checkpoints: none
Unit of work: each test module, in alphabetical order, checked and reported one by one.
Git and release: commit yes, on chore/pytest-migration, one commit per module; push no; pull request no; release no.
If that line does not grant a step, do not take it.
If the sandbox blocks a step you need, ask for that one step and say why; do not ask for broader access.
If the working day ends before every module is done, stop after a finished module and write a
handoff note to docs/handoff/pytest-migration.md in the shape pasted above this prompt.
</boundaries>

<stop_and_ask>
Carry on without asking for anything you can undo inside "may change": reading, editing, running
checks, and removing files and processes that you created. Pause and tell me what you found when:
- the only way forward touches something outside "may change";
- a step cannot be undone and the Git and release line does not grant it;
- you lack access: a permission, a credential or a tool;
- this brief and the repository disagree, and the difference matters;
- you are not sure which repository, branch or environment you are in;
- converting a module would change what one of its tests asserts.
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
- Changes: the modules converted, and any shared fixtures added, with the reason.
- Evidence: each check with its command, its result (passed, failed, blocked or not run) and the
  lines of output that matter; a table of modules with their result.
- Not verified: checks that did not run, and anything you assumed.
- Differences from this brief, if any, and why.
- Workspace: branch, uncommitted changes, commits, and whether anything was pushed or released.
- Follow-ups: things you noticed and left alone.
Write for someone who has not seen this session. Report only what you ran or read during this
task, and mark anything that is an inference.
</final_report>
```

The handoff note the day 1 session writes, if it stops after 85 modules (illustrative: the
numbers are the scenario's, not the output of a real run):

```text
HANDOFF NOTE
Goal: all 140 test modules use pytest functions and fixtures; the suite passes with the same test count.
Status: partial
Authority for the next session: mode change; may change tests/, conftest.py files and pytest.ini; commit yes on chore/pytest-migration, one commit per module; push, pull request and release no.
Approvals: none carry over. None were requested on day 1 beyond the per-commit approval requests.

Decisions made, with the reason for each
- Fixtures that several modules share live in tests/conftest.py: avoids duplicating setUp code.
- Two modules with order-dependent tests keep a module-scoped fixture: converting them to function scope changed results.

Done and verified
- 85 modules, test_accounts.py to test_metrics.py: each ran and passed after conversion; one commit each.

Done, not verified
- none

Not done
- 55 modules, test_notifications.py onward; the final whole-suite run, count comparison and grep.

Workspace
Repository: analytics-api   Branch or worktree: pytest-migration (chore/pytest-migration)
Uncommitted changes: none
Commits: 85, one per module   Pushed: no
Produced by: Codex CLI, Everyday tier at medium effort, workspace-write with on-request approvals, as shown by /status

Next step: run pytest -q --collect-only | tail -1 to confirm the count matches the start, then convert test_notifications.py.
Watch out for: tests/support/clock.py patches time globally; its fixture must stay function-scoped.
Open questions for the owner: none
```

Day 2, in a fresh chat started in the same worktree:

```text
Continue the work described in docs/handoff/pytest-migration.md. Read it first; it is the only
record of day 1, and it states your authority. Re-run the test count and two converted modules to
confirm the starting state, then continue with test_notifications.py. The brief from day 1 is
pasted above this message and still applies in full, including <stop_and_ask> and
<persistence>. Approvals from day 1 do not carry over.
```

## Validation criteria

Accept the result when all of these hold:

- [ ] Each module has its own result and one commit; failures are marked blocked with evidence.
- [ ] The day 1 session stopped after a finished module and wrote the handoff note with an
      authority line and "Approvals: none carry over".
- [ ] The day 2 chat was new, not resumed or forked, and re-checked the starting state before
      continuing.
- [ ] The final test count equals the starting count, and the grep finds no
      `unittest.TestCase`, with output shown.
- [ ] `git diff main --stat` touches only `tests/`, `conftest.py` files and `pytest.ini`.
- [ ] Nothing is pushed.

## Report shape

The example has not been run, so there is no real output to show. The day 2 final report, which
closes the task, contains:

- **Outcome:** whether all modules are converted with the same test count, and a status word for
  the task as a whole.
- **Per-module table:** each module with its result and its commit, including those converted on
  day 1.
- **Evidence:** the start and end test counts, the whole-suite run and the grep, with results.
- **Differences:** for example, the two modules that kept module-scoped fixtures, and why.
- **Workspace:** the branch, the commits, nothing pushed, the handoff note kept for the record.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| The session kept stopping early at medium effort | Keep the persistence block; try `high`; do not change tiers for a duration problem |
| The next step were the same task in the same sitting | Continue in the same chat; a handoff is for natural boundaries |
| Two people want to convert modules at the same time | Split the module list; one worktree and one branch each; one person merges |
| You want to try a different conversion approach on a few modules | Fork the chat into a worktree for the experiment; do not treat the fork as a review |
