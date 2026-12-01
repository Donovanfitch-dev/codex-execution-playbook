# Example 6: Independent verification in a fresh, read-only run

Templates used: [run card](../templates/run-card.md), [review brief](../templates/review-brief.md).

## Situation

The branch `fix/reset-token-single-use` from [example 5](05-security-sensitive-change.md) is
committed locally and its session reported rung 2: the targeted tests and the full suite passed.
Because it changes authentication, the team requires an independent review (rung 4) before a pull
request, and a person's review before merge.

The reviewer must not share the author's reasoning. The team runs it as a non-interactive
`codex exec` job in a `read-only` sandbox, from a fresh process, with only the criteria and the
diff. That gives a review that cannot edit the branch, does not carry the author's conversation,
and leaves a log.

## Configuration

```text
RUN CARD
Task:             An independent verdict on whether fix/reset-token-single-use meets its criteria, with evidence for every finding.
Where:            member-portal, branch fix/reset-token-single-use, clean working tree
Session:          independent review

Scope
May change:       nothing
Must not change:  every file; the reviewer does not edit, commit or fix
Ownership:        maintenance (the reviewer changes nothing)

Authority
Mode:             review
Git and release:  commit no, push no, pull request no, release no

Proof
Done when:        the report gives a verdict, checks each criterion with a result, and gives file,
                  line and a way to see it fail for each finding (rung 4 for the change)
Checks:           pytest tests/auth -q; reading git diff main...fix/reset-token-single-use

Exit
Pause when:       not applicable: the run is non-interactive, without --approve-for-me; anything needing approval fails
If it misses:     re-run once with a corrected brief; otherwise review by hand

Plan (also stated in the prompt)
Packaging:        master
Topology:         single thread, fresh process, no access to the author's conversation
Checkpoints:      none
Unit of work:     each criterion, checked and reported one by one

Session settings (applied in the tool)
Model:            Advanced (GPT-6.2 Astra)
Effort:           high
Speed:            standard
Environment:      local, non-interactive (codex exec)
Sandbox:          read-only
Approvals:        none: non-interactive without --approve-for-me, so anything needing approval fails
Availability:     codex --version and a one-line codex exec probe before the run, 2026-11-30
```

### Why this configuration

- **A fresh process, not a fork.** A forked chat preserves the original transcript, so it would
  carry the author's reasoning. A new `codex exec` run starts with only what the brief gives it.
- **`read-only`, non-interactive.** The reviewer cannot write. `codex exec` runs in a `read-only`
  sandbox by default, and the vendor's subagents page notes that when a run cannot surface an
  approval, an action that needs one fails. Nothing can be approved by accident because no one is
  there to approve it. The flag is still written out, so the command says what it does.
- **No `--approve-for-me`.** That flag would send approval requests to automatic review and run
  with the `workspace-write` sandbox, so the reviewer could write. A read-only review has nothing
  that needs approving.
- **Advanced tier at high effort.** A reviewer should be at least as capable as the author, and
  the author ran on the Advanced tier.
- **Criteria, not the story.** The brief lists the done conditions from example 5 and the agreed
  design, but not the author's analysis note or report.

## Prompt

Saved as `review-brief.txt` and run from the repository root:

```bash
codex exec --model gpt-6.2-astra --sandbox read-only - < review-brief.txt
```

The brief:

```text
<task>
Review the diff between main and fix/reset-token-single-use against the criteria below.
Mode: review. Do not edit files or fix what you find.
Git and release: commit no; push no; pull request no; release no.
</task>

<criteria>
The change is correct only if:
- A reset token can be redeemed at most once; a second use is rejected.
- A token older than 30 minutes is rejected.
- All of a user's outstanding tokens are rejected after the user's password changes.
- A fresh token redeemed once within 30 minutes still works.
- Sign-in, session handling and the reset email are unchanged.
- The migration only adds a nullable used_at column, and rolls back cleanly.
</criteria>

<sources>
The change: git diff main...fix/reset-token-single-use
The specification: the agreed design is single use through a nullable used_at column, a
30-minute lifetime, and invalidation by comparing the token's issue time with the password's
change time.
You may read any file in the repository and run read-only commands and the test suite.
</sources>

<focus>
Report defects that affect: correctness, security and the stated criteria. Look in particular
at two reset requests racing each other, time zones in the expiry comparison, and whether
redeeming and marking used happen in one transaction.
Skip style, naming and formatting unless they hide a defect.
"No defects found" is an acceptable result; do not invent findings to fill the report.
</focus>

<final_report>
Verdict first: meets the criteria, does not meet them, or cannot tell.
Then one entry per finding, most severe first:
- Where: file and line.
- What is wrong, in one sentence.
- How to see it fail: an input, a command or a sequence of steps.
- Severity: blocks release, should fix, or note.
- Confidence: confirmed by running something, or inferred from reading.
Then: which criteria you checked and how, each with its result (passed, failed, blocked or
not run), and which you could not check.
</final_report>
```

## Validation criteria

Accept the review when all of these hold:

- [ ] The verdict comes first, and each of the six criteria has a result and a method.
- [ ] Every finding has a file and line, a way to see it fail, and a confidence label.
- [ ] `git status --short` is empty after the run: the reviewer changed nothing.
- [ ] Each finding marked "blocks release" is reproduced by a person or a new change-mode task
      before anything is fixed.
- [ ] A criterion the reviewer could not check (for example, the migration, if it could not reach
      a database from a read-only sandbox) is reported as blocked or not run, not as passed.

## Report shape

The example has not been run, so there is no real output to show. A complete review contains:

- **Verdict first:** meets the criteria, does not meet them, or cannot tell.
- **Findings, most severe first:** each with file and line, what is wrong, a way to see it fail, a
  severity and a confidence label.
- **Criteria coverage:** the six criteria, each with how it was checked and its result (passed,
  failed, blocked or not run).
- **Limits:** anything the read-only sandbox prevented, stated as a limit of the review.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| The review must run in CI on every pull request | Keep the same flags and brief in the job; pin the model, and fail the job when the verdict is not "meets the criteria" |
| The diff is small and low risk | `/review` in a fresh chat may be enough; keep the criteria |
| The reviewer must run the migration to check it | That needs a writable test database; run it as a separate check, not by loosening the reviewer's sandbox |
| You only have access to the author's chat | Start a new chat anyway; a fork or the same chat is not an independent review |
