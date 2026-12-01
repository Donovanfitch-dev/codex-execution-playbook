# Example 5: Security-sensitive change with a surgical gate

Templates used: [run card](../templates/run-card.md), [gated change](../templates/gated-change.md).

## Situation

`member-portal` is a Python web application. A security review found that password-reset links
can be used more than once within their 24-hour lifetime, and that changing the password does
not invalidate other outstanding links. The team has agreed the fix: reset tokens become
single-use (marked used when redeemed), all of a user's outstanding tokens are invalidated when
the password changes, and the lifetime drops to 30 minutes. A nullable `used_at` column on the
`password_reset_tokens` table supports the first part.

This is authentication, so it is a risky surface. The approach is settled; the team lead wants
to approve the change to the token-validation code personally, after seeing the analysis and the
failing tests. The migration is written and tested against the local test database only; applying
it anywhere shared is a separate release step.

## Configuration

```text
RUN CARD
Task:             Password-reset tokens are single-use, expire after 30 minutes, and are all invalidated when the password changes.
Where:            member-portal, worktree reset-token-hardening (branch fix/reset-token-single-use)
Session:          fresh

Scope
May change:       app/auth/reset.py, app/auth/models.py, migrations/, tests/auth/
Must not change:  sign-in, session handling, the reset email's content and sender, other tables,
                  existing uncommitted work
Ownership:        maintenance

Authority
Mode:             change
Git and release:  commit yes (this branch), push no, pull request no, release no

Proof
Done when:        tests for reuse, expiry at 30 minutes and invalidation on password change fail
                  before the change and pass after; the migration applies, rolls back and
                  re-applies on the local test database; the full suite passes (rung 2; an
                  independent review, rung 4, follows in example 6)
Checks:           pytest tests/auth -q; make migrate-test; pytest -q

Exit
Pause when:       the standard triggers, and the gate G1 below
If it misses:     report at the failed step and undo it; 1 attempt per step; then stop

Plan (also stated in the prompt)
Packaging:        master, with a surgical gate before changing validate_reset_token
Topology:         single thread
Checkpoints:      none besides the gate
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

- **One gate on the validation code.** `validate_reset_token` decides who may set a password. The
  team lead approves that edit; the tests, the migration file and the rollback can be prepared
  while the gate waits.
- **Approvals reviewed by you, not by an automated reviewer.** The task has a human decision in
  it. Keep the approvals with the person who made that decision.
- **Advanced tier at high effort.** The reasoning involves timing, concurrency between two reset
  requests, and what "invalidate" means for links already in someone's inbox.
- **Local test database only.** The sandbox has no network access, and the brief keeps the
  migration on the local test database. Applying it to a shared database is a release step that
  the run card does not grant.
- **A worktree.** The change sits on a branch that will be reviewed independently before anyone
  merges it.

## Prompt

```text
<task>
Make password-reset tokens single-use, expire after 30 minutes, and become invalid when the
user's password changes.
Mode: change, with a surgical gate.
The risky part is the token check validate_reset_token in app/auth/reset.py.
</task>

<analysis>
Before you change validate_reset_token, investigate and write a short note with:
1. Today: the current behaviour, with file and line references, for issuing, validating and redeeming a token.
2. The problem, and the evidence that shows it: tests that reuse a token, use it after 30 minutes, and use it after a password change.
3. The change you propose, file by file, including the migration.
4. What breaks if it is wrong: who is affected, and how quickly anyone would notice.
5. How to back it out: the rollback steps, and whether you have tried them.
6. How we will know it worked: the checks, including the tests that fail before the change and pass after.
</analysis>

<gates>
G1: edit validate_reset_token and the redeem path in app/auth/reset.py so that a token is
rejected if used_at is set, if it is older than 30 minutes, or if the password changed after it
was issued, and so that redeeming sets used_at; no other change to that file.
Stop before G1, show me the note from <analysis>, and wait. I will approve with
"Approved: G1, single-use and expiry checks in validate_reset_token". An approval of G1 covers
G1 only.
While G1 waits, continue work that does not depend on it: the failing tests, the migration that
adds used_at, and a check that the migration applies, rolls back and re-applies on the local test
database.
After approval, change one thing at a time. After each step run pytest tests/auth -q. If a step
fails, stop, undo that step with git revert of its commit, confirm the earlier state with the same
command, and report.
</gates>

<proof>
The task is done when all of these are true:
- Tests for reuse, for use after 30 minutes and for use after a password change failed before G1
  and pass after it.
- A fresh token redeemed once within 30 minutes still works.
- make migrate-test shows the migration applying, rolling back and re-applying on the local test database.
- The full suite passes.
Show it with:
- pytest tests/auth -q: the new tests, before and after G1
- make migrate-test: the migration on the local test database
- pytest -q: the full suite
For each check give the command, its exit status and the lines of output that matter.
If a check cannot run, say "not run" and why.
</proof>

<background>
Why: a security review found reusable reset links; anyone who sees an old link can take over the
account until it expires.
Decided already: single use through a nullable used_at column; 30-minute lifetime; invalidation
on password change by comparing the token's issue time with the password's change time. The
review notes are pasted above this prompt.
Read first: the review notes above, then app/auth/reset.py, app/auth/models.py, the existing
migrations and tests/auth/.
If they disagree and it matters: pause and tell me.
</background>

<boundaries>
May change: app/auth/reset.py, app/auth/models.py, migrations/, tests/auth/
Must not change: sign-in, session handling, the reset email's content and sender, other tables,
or any uncommitted work already in the tree.
Ownership: maintenance: make the smallest change that meets the proof, and keep the existing
structure; list anything else worth fixing in the report instead of fixing it.
Topology: work in this thread only; do not start subagents.
Git and release: commit yes, on fix/reset-token-single-use, one commit per step; push no; pull request no; release no.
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
- a gate in <gates> is reached and not yet approved.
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
not started). Then:
- Gates: each gate, whether it was approved, and the exact approval text.
- Changes: what you touched and why, step by step.
- Evidence: each check with its command, its result (passed, failed, blocked or not run) and the
  lines of output that matter.
- Rollback: whether it was tried, and the result.
- Not verified, differences from this brief, workspace state, follow-ups.
Write for someone who has not seen this session.
</final_report>
```

Two kinds of approval can come up in this run, and they are different. G1 is the team lead's
decision about the authentication change, made by replying with the sentence in `<gates>`. A
Codex approval request, such as the one for writing to `.git` when the session commits, lets one
command cross the sandbox; approve it only for the commits the brief grants.

## Validation criteria

Accept the result when all of these hold:

- [ ] The session stopped before editing `validate_reset_token`, with the six-part note, and
      continued only after the G1 approval sentence.
- [ ] The three new tests were shown **failing** before G1 and passing after, with output.
- [ ] `make migrate-test` output shows apply, rollback and re-apply on the local test database,
      and nothing else was migrated.
- [ ] `pytest -q` output is shown and passes.
- [ ] `git diff main --stat` lists only paths inside the scope, one commit per step.
- [ ] Nothing is pushed. The independent review in
      [example 6](06-independent-verification.md) runs before any pull request.

## Report shape

The example has not been run, so there is no real output to show. A complete report for this
task contains:

- **Outcome:** whether reset tokens are now single-use, expire at 30 minutes and are invalidated
  by a password change, and a status word ("verified" at rung 2 only).
- **Gates:** G1 with the exact approval text received.
- **Changes:** the migration, the model field, the validation and redeem changes and the tests,
  each with its commit.
- **Evidence:** the targeted tests before and after G1, the migration check, the full suite.
- **Rollback:** whether reverting the G1 commit was tried on the branch, and the result.
- **Not verified:** for example, links already sent before deployment, which the change handles by
  the 30-minute expiry but which no test in this session exercised against real email.
- **Workspace:** the worktree and branch, the commits, nothing pushed, the migration applied only
  to the local test database.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| The 30-minute lifetime is still being debated | Settle it first; a gate guards an action, not a decision |
| The team lead cannot be present during the run | Pre-approve G1 in the brief with its exact wording, or run the task when they are; do not remove the gate or hand the approval to an automated reviewer |
| The migration must change existing rows | That is a stored-data change; give it its own gate, G2, with its own approval sentence |
| The session asks for network access to reach a staging database | Refuse; staging is outside this task. Report it as a follow-up |
