# Testing and verification

"Done" is a claim. Verification is the evidence for it. This chapter gives a way to say how much
evidence a task needs and how to ask for it.

## The verification ladder

Each rung proves more than the one below it, and costs more.

| Rung | Evidence | What it proves | What it does not prove |
| --- | --- | --- | --- |
| 0. Assertion | "It should work now" | Nothing | Everything |
| 1. Static | Build, type check, lint pass | The code is well-formed | That it does the right thing |
| 2. Tested | Targeted tests pass, including one that failed before the change | The stated behaviour, for the cases tested | Untested paths; integration |
| 3. Observed | The real program was run and the result looked at | The behaviour a user would see | Cases nobody tried |
| 4. Independently reviewed | A reviewer with fresh context checked the change against the criteria | That someone other than the author could not break it | What the criteria left out |
| 5. Human reviewed | A person read the change and the evidence | Accountability | Nothing automatic |

Write the required rung into the prompt's `<proof>` block. If you do not say, you will usually
get rung 1 reported as rung 3.

## Minimum rung by change type

These are the rungs a change should reach before it is merged or released. They are starting
points, not rules.

| Change | Minimum |
| --- | --- |
| Documentation, comments, formatting | 1 |
| Routine, bounded code change | 2 |
| Bug fix | 2, with the bug reproduced first |
| User-visible behaviour | 3 |
| [Risky surface](04-authority-and-safety.md#risky-surfaces-propose-first) | 4, then 5 before release |
| Anything published or deployed | 5 |

## Asking for evidence

The vendor's [best practices](https://learn.chatgpt.com/guides/best-practices) guide says not to
stop at asking for a change: ask Codex to create tests when needed, run the relevant checks,
confirm the result and review the work before you accept it. Ask for three things per check:

1. The exact command.
2. The result: exit status and the relevant lines of output, not the whole log.
3. What the check covers, in one line.

### Reproduce before fixing

For a bug, the first deliverable is a failing check: a test or a command that shows the bug. The
fix is finished when that same check passes. Without the "before", a passing "after" proves
little.

### Unknown is not pass

A check that did not run is reported as **not run**, with the reason. It is never folded into
"passing". The same goes for a check that was skipped, timed out, was blocked by the sandbox, or
ran against the wrong target. Each check gets exactly one result:

| Result | Meaning |
| --- | --- |
| **passed** | It ran in this session and the output shows success |
| **failed** | It ran in this session and the output shows failure |
| **blocked** | It could not run because of a named blocker, such as a sandbox denial, a refused approval or a missing credential; the report names it |
| **not run** | It was planned and not executed |

A claim that no check in this session supports is **unverified**, however likely it is. Never
report a planned check as run, or a build as proof of behaviour it does not test.

### Match the check to the claim

| Claim | A check that supports it |
| --- | --- |
| "It compiles" | Build |
| "The function returns the right value" | Unit test on that function |
| "The endpoint rejects bad input" | A request with bad input and the observed response |
| "The migration is reversible" | Apply, roll back, apply again on a copy of the data |
| "Nothing else changed" | The diff, limited to the scope; the existing test suite |

## Mission-bound independent verification

When independent review is required, agree on the verification route in the mission record.
The reviewer must be fresh, suitably isolated, authorized and distinct from the implementer.
Bind the report to the exact candidate identity, mission and verification context. Record check
results, findings, unknowns and checks that must run in CI or another environment. A blocked
check is not a pass. Validate that the evidence still applies before publication; any corrected
candidate must be reverified. Use only explicitly qualified automation; fall back to the
authorized manual route when qualification, provenance, isolation or scope cannot be established.

## Independent review

Self-review catches slips. It rarely catches a wrong assumption, because the reviewer shares it.
An independent reviewer is a session that did not write the change and has not read the author's
reasoning.

In Codex you have three ways to get one, in increasing independence:

| Route | What it is | Independence |
| --- | --- | --- |
| `/review` | A built-in command. The vendor's [code review](https://learn.chatgpt.com/docs/code-review) page says it starts a dedicated reviewer that reads the selected diff (against a base branch, uncommitted changes, or a commit) and reports prioritized findings without changing your working tree | Read-only by design. The page does not say how much of the current chat it sees, so for rung 4 run it from a fresh chat |
| A fresh chat with the review brief | A new conversation that receives only the criteria and the change | Independent of the author's conversation |
| A non-interactive run | `codex exec` with the review brief, in a `read-only` sandbox, for example in CI | Independent, repeatable, and leaves a log |

A forked chat is not an independent reviewer: a fork preserves the original transcript. And if
Codex memories are enabled, a new chat can still draw on context remembered from the author's
work; turn memories off for the reviewer's chat with `/memories`.

How to set one up:

- **Give it the criteria and the change, not the story.** The reviewer receives the task's done
  conditions and the diff. It does not receive the author's explanation of why the change is
  right.
- **Make it read-only.** Use the `read-only` sandbox where you can, in addition to telling it not
  to edit. A reviewer that edits becomes a second author.
- **Tell it what matters.** Ask for defects that affect correctness, security or the stated
  criteria, and to skip style. A reviewer told to find problems is likely to find something,
whether or not it matters.
- **Ask for evidence with each finding**: file and line, why it is a defect, and a way to see it
  fail.
- **Allow "nothing found".** A review that must produce findings will invent them.

Then verify the findings before acting on them. A reviewer's claim is evidence, in the same
confident voice whether it is right or wrong. The [review brief](../templates/review-brief.md) is
written for this.

## Checks the session can run by itself

A check the session can run closes the loop without you. Put the command that runs your checks in
`AGENTS.md`; the vendor's guidance lists build, test and lint commands among the most useful
things an `AGENTS.md` can contain. For repeated review behaviour, the same guidance suggests a
review checklist file that `AGENTS.md` points to.

## What verification is not

- **Not more agents.** Three agents agreeing on an unverified claim is one unverified claim.
- **Not more effort.** A session checking its own work shares its own assumptions, however much
  effort it spends.
- **Not a longer report.** Evidence is a command and its output, not a paragraph of reassurance.
- **Not an approval.** An approved command ran; it did not necessarily work.
- **Not a template check.** A script that confirms a prompt contains the right sentences, like
  this repository's checker, catches a dropped safeguard. It cannot tell you the session followed
  the prompt, or that the prompt is safe for your task. Read the filled-in prompt.
