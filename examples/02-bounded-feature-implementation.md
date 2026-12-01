# Example 2: Bounded feature implementation

Templates used: [run card](../templates/run-card.md),
[execution prompt](../templates/execution-prompt.md).

## Situation

`shipping-rates` is a TypeScript service that prices deliveries. Rules live in
`src/rules/`, one file per rule, and are applied in the order listed in `src/rules/index.ts`. The
business wants a new rule: free standard shipping when the basket total is at or above a
threshold that differs by region. The thresholds are configuration, not code, and the existing
`config/regions.json` already holds per-region settings.

The feature fits the existing structure: one new rule file, a new field in the region
configuration, tests, and one line in the rule list. Nothing about it is risky in the sense of
[risky surfaces](../docs/04-authority-and-safety.md#risky-surfaces-propose-first): no stored data
changes and no permissions change.

## Configuration

```text
RUN CARD
Task:             Standard shipping is free when the basket total meets the region's configured threshold.
Where:            shipping-rates, worktree free-shipping (branch feat/free-shipping-threshold)
Session:          fresh

Scope
May change:       src/rules/, config/regions.json, config/schema.ts, tests/rules/
Must not change:  prices for baskets below the threshold, express shipping, the public HTTP API,
                  existing uncommitted work
Ownership:        maintenance

Authority
Mode:             change
Git and release:  commit yes (this branch), push no, pull request no, release no

Proof
Done when:        tests show free standard shipping at and above the threshold and the old price
                  just below it, per region; a region without a threshold behaves as before;
                  the full suite and the type check pass (rung 2)
Checks:           npm test -- rules; npm test; npm run typecheck

Exit
Pause when:       the standard triggers, and a change to the public API's request or response shape
If it misses:     fix the brief once, then effort one level up; 2 attempts; then stop and report

Plan (also stated in the prompt)
Packaging:        master
Topology:         single thread
Checkpoints:      none
Unit of work:     the whole task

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

- **Everyday tier at medium.** The design is clear and the existing rules show the pattern. The
  vendor's model selection guide pairs its everyday model at medium with fixing bugs and adding
  features in an existing codebase.
- **Master packaging.** The outcome, scope and proof are all known, so one brief carries the work
  to the report; there is nothing for a plan review to decide.
- **A worktree.** The session works in parallel with you on the same repository, so it gets its
  own checkout.
- **Commit, but no push.** A local commit makes the change easy to review and to drop. Pushing
  waits for your review.
- **No subagents.** The new rule, its configuration and its tests depend on each other.

## Prompt

```text
<task>
Add a rule that makes standard shipping free when the basket total is at or above the region's
configured threshold.
Mode: change
</task>

<proof>
The task is done when all of these are true:
- For each region with a threshold, tests show free standard shipping at the threshold, above it,
  and the old price one cent below it.
- A region without a threshold prices standard shipping exactly as before.
- Express shipping is unaffected, shown by its existing tests.
- The full suite and the type check pass.
Show it with:
- npm test -- rules: the new rule's tests
- npm test: the full suite
- npm run typecheck: types, including the configuration schema
For each check give the command, its exit status and the lines of output that matter.
If a check cannot run, say "not run" and why.
If a check fails: fix it if the fix is inside "may change"; otherwise stop and report.
</proof>

<background>
Why: the pricing team wants to run regional free-shipping offers without a code change each time.
Decided already: the threshold is an optional field freeStandardShippingFrom on each region in
config/regions.json, in the region's currency, inclusive; absent means no free shipping.
Found so far: rules are applied in the order in src/rules/index.ts; the new rule must run after
the base price rule and before rounding.
Read first: src/rules/index.ts, then two existing rules in src/rules/, then config/schema.ts and
config/regions.json, then tests/rules/.
If they disagree and it matters: pause and tell me.
When I review this, I will look for: the boundary tests at the threshold, and the rule's position
in the list.
</background>

<boundaries>
May change: src/rules/, config/regions.json, config/schema.ts, tests/rules/
Must not change: prices below the threshold, express shipping, the public HTTP API, or any
uncommitted work already in the tree.
Ownership: maintenance: make the smallest change that meets the proof, and keep the existing
structure; if you notice something else worth fixing, list it in the report instead of fixing it.
Packaging: master: carry the task through investigation, the change, the checks and any fixes
they need, to the final report, without stopping to return a plan.
Topology: work in this thread only; do not start subagents.
Checkpoints: none
Unit of work: the whole task
Git and release: commit yes, on feat/free-shipping-threshold, one commit; push no; pull request no; release no.
If that line does not grant a step, do not take it.
If the sandbox blocks a step you need, ask for that one step and say why; do not ask for broader access.
</boundaries>

<stop_and_ask>
Carry on without asking for anything you can undo inside "may change": reading, editing, running
checks, and removing files and processes that you created. Pause and tell me what you found when:
- the only way forward touches something outside "may change";
- a step cannot be undone and the Git and release line does not grant it;
- you lack access: a permission, a credential or a tool;
- this brief and the repository disagree, and the difference matters;
- you are not sure which repository, branch or environment you are in;
- the public API's request or response shape would have to change.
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
- Changes: what you touched and why.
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

The commit writes to the repository's `.git` directory, which Codex protects as read-only inside
the sandbox, so expect an approval request when the session commits. The brief grants the commit;
approve that request, and only that one.

## Validation criteria

Accept the result when all of these hold:

- [ ] Tests exist at the threshold, above it and one cent below it, for at least two regions, and
      for a region without a threshold.
- [ ] `npm test -- rules`, `npm test` and `npm run typecheck` output is shown and passes.
- [ ] The new rule is placed after the base price rule and before rounding in `src/rules/index.ts`.
- [ ] `git diff main --stat` lists only paths inside the scope, and there is one commit.
- [ ] Nothing is pushed.

## Report shape

The example has not been run, so there is no real output to show. A complete report for this
task contains:

- **Outcome:** whether the free-shipping rule works for regions with and without a threshold,
  and a status word.
- **Changes:** the new rule file, the schema field, the configuration entries and the tests, each
  with its reason; the commit hash.
- **Evidence:** the three commands with their results and summary lines.
- **Not verified:** for example, currency rounding for regions whose currency has no minor unit,
  if no test covers it.
- **Workspace:** the worktree and branch, one commit, nothing pushed.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| The threshold had to be stored in the database instead of configuration | Stored data changes; propose first, then a gated change |
| The rule order is unclear or contested | Run Plan mode or a propose-mode task first; the approach is not settled |
| The same rule is needed in four other services | Finish and review this one; then one work item per service, each in its own repository session |
