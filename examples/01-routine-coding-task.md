# Example 1: Routine coding task

Templates used: [run card](../templates/run-card.md), [quick prompt](../templates/quick-prompt.md).

## Situation

`recipe-cli` is a small Python command-line tool for searching a recipe collection.
`recipes search "   "` (a query made only of spaces) currently crashes with a traceback from deep
inside the index code. It should print a one-line error and exit with status 2, like the tool's
other usage errors.

The command handler is one file, its tests are one file, and `pytest` is already set up.

## Configuration

```text
RUN CARD
Task:             recipes search with a blank query prints a usage error and exits 2, without a traceback.
Where:            recipe-cli, branch fix/blank-search-query
Session:          fresh

Scope
May change:       recipe_cli/commands/search.py, tests/test_search.py
Must not change:  results for non-blank queries, other commands, existing uncommitted work
Ownership:        maintenance

Authority
Mode:             change
Git and release:  commit no, push no, pull request no, release no

Proof
Done when:        "", "   " and a tab-only query each exit 2 with a one-line error; a normal query
                  still returns results; tests cover all four (rung 2)
Checks:           pytest tests/test_search.py -q; ruff check recipe_cli

Exit
Pause when:       the change needs a file outside the two named above
If it misses:     fix the brief once, then effort one level up; 2 attempts; then stop and report

Plan (also stated in the prompt)
Packaging:        master
Topology:         single thread
Checkpoints:      none
Unit of work:     the whole task

Session settings (applied in the tool)
Model:            Everyday (GPT-6.2 Sol)
Effort:           low
Speed:            standard
Environment:      local
Sandbox:          workspace-write (no extra writable roots; network off)
Approvals:        on-request, reviewed by user
Availability:     /model and /status at session start, 2026-11-30
```

### Why this configuration

- **Everyday tier.** The path is known (validate one argument in one handler) and a test catches
  a wrong result. That is the default tier and the vendor's suggested starting point.
- **Low effort.** The task is well scoped and the check is strong, so a lower level is a
  reasonable first try. If it misses for lack of reasoning, the run card says to go up one level.
- **Local environment.** The change is small and you are working alongside it; a worktree would
  add setup without adding safety.
- **`workspace-write` with approvals by you.** Nothing in this task should need to leave the
  workspace or use the network. If Codex asks to, that is information.
- **Quick prompt.** Four lines carry everything the session needs.

## Prompt

```text
Make `recipes search` print "error: search query is empty" to stderr and exit 2 when the query is
empty or only whitespace, in recipe_cli/commands/search.py. Non-blank queries behave as before.
Change only what this needs; leave other files and any uncommitted work alone. Do not install anything.
Done when `pytest tests/test_search.py -q` and `ruff check recipe_cli` pass; show me their output.
Add tests in tests/test_search.py for "", "   ", a tab-only query and a normal query.
Do not commit or push. Finish with: what changed, the check results, anything you did not verify.
```

## Validation criteria

Accept the result when all of these hold:

- [ ] The test file has cases for `""`, `"   "`, a tab-only query and a normal query, and the
      first three assert exit status 2 and the error line.
- [ ] `pytest tests/test_search.py -q` output is shown and passes.
- [ ] `ruff check recipe_cli` output is shown and reports no new findings.
- [ ] `git diff --stat` lists only the two files named in the scope.
- [ ] The report says the work is uncommitted, and Codex made no approval request.

## Report shape

The example has not been run, so there is no real output to show. A complete report for this
task contains:

- **Outcome:** one sentence naming the new behaviour for blank queries, and a status word.
  "Verified" only if both checks ran and passed in the session.
- **Changes:** the two files, one line each.
- **Evidence:** the two commands, each with its result (passed, failed, blocked or not run) and
  its summary line.
- **Not verified:** normally "none" for a task this size.
- **Workspace:** the branch, the changes left uncommitted, nothing pushed.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| Argument validation is shared by every command | The scope grows; write a full brief and consider `medium` effort |
| There is no test suite | Set one up as a separate work item first; without a check, do not use `low` |
| The same fix is needed in twelve commands | Make one command the [unit of work](../docs/02-topology-and-strategy.md#unit-of-work-is-there-a-list), with a per-command check |
