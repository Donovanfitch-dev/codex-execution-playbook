# Example 3: Complex debugging across services

Templates used: [run card](../templates/run-card.md),
[execution prompt](../templates/execution-prompt.md),
[subagent brief](../templates/subagent-brief.md).

## Situation

`ledger-sync` is a repository with two services that share a Postgres database: `ingest-worker`
consumes payment events from a queue and writes ledger entries, and `api` lets support staff
re-submit failed events. A few times a week, one payment produces two ledger entries. Nobody has
reproduced it on purpose. The logs suggest it happens near queue redeliveries, but support
re-submissions happen around the same times.

The cause is unknown and could sit in either service or between them. Fixing the wrong thing on a
ledger path is expensive, so the work is split into two work items:

1. **Investigate.** This example. Find the cause, with evidence, and propose a fix. No code
   changes.
2. **Change.** A later gated change implements the agreed fix (the pattern is shown in
   [example 5](05-security-sensitive-change.md)).

## Configuration

```text
RUN CARD
Task:             A report that identifies why one payment can produce two ledger entries, with evidence, and proposes a fix.
Where:            ledger-sync, branch main (read only)
Session:          fresh

Scope
May change:       nothing
Must not change:  every file; the database; the queue
Ownership:        maintenance

Authority
Mode:             investigate
Git and release:  commit no, push no, pull request no, release no

Proof
Done when:        the report names the cause, shows the code path in both services with file and
                  line, explains how the duplicate arises step by step, and describes a test that
                  would fail today; competing explanations are ruled in or out with evidence
Checks:           reading the code and the existing tests; running the existing test suites
                  read-only (pytest -q in each service)

Exit
Pause when:       the standard triggers, and any need to connect to a real database or queue
If it misses:     report what was ruled out and what remains; no second attempt without a new lead

Plan (also stated in the prompt)
Packaging:        master
Topology:         subagents (2, read-only: one traces ingest-worker's redelivery path; one traces api's re-submission path)
Checkpoints:      none
Unit of work:     the whole task

Session settings (applied in the tool)
Model:            Advanced (GPT-6.2 Astra)
Effort:           high
Speed:            standard
Environment:      local
Sandbox:          read-only
Approvals:        on-request, reviewed by user
Availability:     /model and /status at session start, 2026-11-30
```

### Why this configuration

- **Advanced tier at high effort.** Several explanations compete, the evidence is spread across
  two services, and a wrong conclusion leads to a wrong fix on a ledger. The vendor's prompting
  guide for its current models suggests high effort for tracing a suspected cause across several
  systems, and extra high when several causes may interact. Start at high; go up only if the
  report shows the reasoning ran out.
- **Investigate mode with a read-only sandbox.** The tool enforces what the mode says. Nothing on
  this task needs to write.
- **Two read-only subagents.** The two code paths can be traced independently, each produces a lot
  of reading the main thread does not need, and neither writes. That passes the
  [independence test](../docs/02-topology-and-strategy.md#the-independence-test). The main thread
  keeps the reasoning that connects them.
- **No database or queue access.** Reproducing against real infrastructure is a different task with
  different authority.

## Prompt

The execution prompt:

```text
<task>
Find why one payment event can produce two ledger entries, and propose a fix. Do not change code.
Mode: investigate
</task>

<proof>
The task is done when all of these are true:
- The report names the cause and shows the code path in ingest-worker and in api, with file and line.
- It explains, step by step, the sequence of events that produces a duplicate.
- It describes a test that would fail today because of the cause, and where it would live.
- It lists the competing explanations it considered, each ruled in or out with evidence.
Show it with:
- the file and line references for each step
- pytest -q in ingest-worker and in api: the existing suites, read-only, to confirm current behaviour
For each check give the command, its exit status and the lines of output that matter.
If a check cannot run, say "not run" and why.
If a check fails: report it; do not try to fix it.
</proof>

<background>
Why: duplicates reach finance's reconciliation and are corrected by hand.
Decided already: the fix will be made in a separate, gated task after this report is reviewed.
Found so far: duplicates cluster near queue redeliveries; support re-submissions sometimes happen
at the same times; the ledger table has no unique constraint on the event ID.
Read first: ingest-worker/handlers/payment.py, then ingest-worker/queue/consumer.py, then
api/routes/resubmit.py, then the ledger model in shared/models/ledger.py, then the tests.
If they disagree and it matters: the code is the source of truth; say where the tests disagree.
When I review this, I will look for: the step-by-step sequence, and evidence against the
explanation you did not choose.
</background>

<boundaries>
May change: nothing
Must not change: any file, the database or the queue, or any uncommitted work already in the tree.
Ownership: maintenance: make the smallest change that meets the proof, and keep the existing
structure; if you notice something else worth fixing, list it in the report instead of fixing it.
Packaging: master: carry the task through investigation, the change, the checks and any fixes
they need, to the final report, without stopping to return a plan.
Topology: up to 2 subagents, read-only, one purpose each, as set out in the delegation block below.
Checkpoints: none
Unit of work: the whole task
Git and release: commit no; push no; pull request no; release no.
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
- confirming a hypothesis would need a real database, a real queue or network access.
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
- Changes: none; say so.
- Evidence: each check with its command, its result (passed, failed, blocked or not run) and the
  lines of output that matter; then the cause, the sequence and the file and line references.
- Not verified: anything inferred from reading rather than shown by a run.
- Differences from this brief, if any, and why.
- Workspace: confirm nothing changed.
- Follow-ups: the proposed fix and the failing test, as the next work item.
Write for someone who has not seen this session. Report only what you ran or read during this
task, and mark anything that is an inference.
</final_report>
```

Appended to the same message, the delegation block:

```text
<delegation>
Use subagents for this part of the task, and only for this part:
tracing each service's path from receiving a payment event to writing a ledger entry.
Start 2 subagents, one per service:
- Agent 1: in ingest-worker, trace what happens when the queue redelivers an event that was
  already processed, and whether anything prevents a second ledger write.
- Agent 2: in api, trace what happens when support re-submits an event, and whether it checks
  for an existing ledger entry.
Each agent may: read only.
Each agent may not: commit, push, release, contact external services, install anything, start
further agents, or work around a denial. If something is denied or missing, it stops that part
and reports it.
What is already known, so they do not redo it: the ledger table has no unique constraint on the
event ID.
Wait for all agents before continuing.
Each agent returns exactly:
1. Answer: the path as a numbered list of steps with file and line.
2. Evidence: the commands it ran and the relevant output, per item.
3. Confidence: what it checked directly, and what it inferred.
4. Not done: anything it could not complete, and why.
Keep each summary under 400 words, with no full file contents or logs.
Then compare the summaries with the evidence yourself before using them, and resolve any
disagreement by reading the source, not by majority.
</delegation>
```

## Validation criteria

Accept the result when all of these hold:

- [ ] The report states one cause and a step-by-step sequence, with file and line for each step.
- [ ] Each competing explanation is ruled in or out, with the evidence named.
- [ ] The failing test it proposes would fail for the stated reason (check by reading it).
- [ ] The existing suites' output is shown, with results, and nothing was modified:
      `git status --short` is empty.
- [ ] The subagents' summaries were checked against the source in the main thread, not pasted.

## Report shape

The example has not been run, so there is no real output to show. A complete report for this
task contains:

- **Outcome:** the cause in one or two sentences, and a status word. For an investigation,
  "verified" means the conclusion is shown by evidence from the session, not that a fix works.
- **Evidence:** the path through each service with file and line, the sequence that produces a
  duplicate, and the existing suites' results.
- **Ruled out:** each other explanation and the evidence against it.
- **Not verified:** what could only be inferred from reading, such as timing under real load.
- **Proposed fix and failing test:** as the next work item, with the gate it would need.
- **Workspace:** unchanged.

## What would change the recommendation

| If... | Then... |
| --- | --- |
| The duplicate can be reproduced in a local test in minutes | Start with the failing test in a change-mode task; the investigation is small enough to fold in |
| The two paths cannot be understood separately (shared helper with complex state) | Drop the subagents; trace in one thread |
| The report shows several interacting causes | Consider `xhigh` for the next attempt, as the vendor's guidance suggests |
| Confirming the cause needs production logs or database access | That is a different task with different authority; ask for it explicitly |
