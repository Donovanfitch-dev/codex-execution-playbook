# Execution topology, strategy and packaging guide

**Topology** is how many agent threads do the work and who coordinates them. **Strategy** is
where a run pauses and whether it works through a list. **Packaging** is how much of the work one
brief carries, and which single action waits for your approval. All three are separate from model
and effort: a stronger model does not need more agents, and more agents do not make a weak plan
stronger.

## The three topologies

| | Single thread | Subagents | Parallel tasks |
| --- | --- | --- | --- |
| What it is | One conversation does everything | The main thread starts subagents for bounded pieces and collects their results | Separate chats, each in its own worktree or cloud task, that you start and reconcile |
| Who holds the plan | The thread | The main thread | You |
| Pays off when | Steps share context or depend on each other | A side task is read-heavy, independent, or needs fresh eyes | Independent work items that each deserve their own review |
| Main cost | Context fills up on long tasks | More tokens, since each subagent does its own model and tool work | Your time to reconcile; one checkout per task |

**A single thread is the default.** Move off it only when you can name what the extra threads
buy, in a form you could check afterwards: wall-clock time saved on pieces that really are
independent, a noisy exploration kept out of the main thread, or a reviewer that has not seen
the work. "More thorough" is not on that list.

A model that is better at delegating is not a reason to delegate. Delegation quality is a
capability; the number of agents a task may use is your decision.

## Workflow compression: mission to verified outcome

Optimize the complete path from intent to verified outcome, not individual tool calls.
Keep one accountable lead and the smallest coherent mission. Use one authorization and a
canonical mission record for the objective, exact base, scope, risk and trust boundaries,
acceptance gates, verification route, bounded correction budget and conditional publication
terms. State the human decisions and the effects each grant actually covers.

The lead carries out authorized work, runs the repository gates, obtains any required fresh
independent review, resolves findings within budget and records the final state. Do not make
the owner manually relay results, reconstruct context or approve routine transitions.
A verifier receives a bounded brief and returns evidence tied to the candidate; the lead
reconciles the verdict. Direct execution remains the default. Invoke a separate session or
automated verifier only when the route is authorized, available and appropriately qualified;
otherwise use an authorized manual route or stop. Do not equate an automated verdict with
authenticated evidence or an independent review with permission to release.

Keep the mission record current enough to resume without rerunning completed work or losing
effect history. Record owner touches and minutes, elapsed time, verification wait, correction
rounds, handoffs and defects caught. Compare like-for-like missions; do not claim savings from
an untested route or confuse active execution time with total elapsed time.

## The independence test

Before delegating anything, answer three questions about each piece of work you would hand off.

1. **Can it be specified without another piece's result?** If piece B needs to know what piece A
   found, they are one piece.
2. **Does it write to files nobody else writes to?** Two writers on the same files is a merge
   conflict you have scheduled in advance.
3. **Is there one owner for the final reconciliation?** Someone, usually the main thread or you,
   must compare the results against the evidence and resolve disagreements. Summaries do not
   merge themselves.

If any answer is "no", keep the work in one thread, or re-cut the pieces until all three are
"yes".

```mermaid
flowchart TD
    A[Task] --> B{Pieces specifiable<br/>independently?}
    B -- no --> S[Single thread]
    B -- yes --> C{Disjoint write sets<br/>and one reconciler?}
    C -- no --> S
    C -- yes --> D{Each piece needs its<br/>own review or branch?}
    D -- no --> G[Subagents]
    D -- yes --> P[Parallel tasks]
```

## Subagents

The vendor's [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) page
describes the mechanics this playbook relies on:

- Current Codex releases enable subagent workflows by default. Local Codex delegates when you ask
  directly, or when applicable `AGENTS.md` or skill instructions request it. With Ultra, it can
  delegate proactively.
- Subagents inherit the parent's sandbox and approval settings, and, unless set otherwise, its
  model and reasoning effort.
- Each subagent does its own model and tool work, so a subagent workflow consumes more tokens than
  a comparable single-agent run.
- The page suggests parallel agents for read-heavy work such as exploration, tests, triage and
  summarization, and more care with parallel write-heavy work, "because agents editing code at
  once can create conflicts".

Rules for a delegated task:

- **Ask for it explicitly, and say how to divide the work.** The vendor's advice for a subagent
  prompt is to explain how to divide the work, whether to wait for all agents before continuing,
  and what summary to return. The [subagent brief](../templates/subagent-brief.md) covers each.
- **One writer per file set.** Prefer read-only subagents. If two agents must edit, give each its
  own worktree and make the main thread the only one that merges.
- **Do not delegate a lookup.** If you already know which file to read, read it.
- **Do not duplicate.** Once a task is delegated, wait for the result instead of also doing it.
- **Set the worker's model on purpose.** Custom agents defined in `.codex/agents/` (project) or
  `~/.codex/agents/` (personal) can set their own model and instructions.
- **State a budget.** Write the number of subagents and the purpose of each on the run card. If
  the run needs more, that is a change of plan, not a detail.
- **Check what can start delegation.** If a standing instruction file or skill tells Codex to
  delegate, it will, so review those lines (see
  [standing instructions](03-prompt-construction.md#keep-standing-instructions-current)). When
  a task must run in one thread, say so in the prompt, and consider turning the multi-agent tools
  off for that run with the documented `agents.enabled = false` setting; then confirm in the
  session that it took effect. A prompt that says "do not delegate" is a request, not a control.

## Parallel tasks

Sometimes the right shape is not subagents inside one conversation but several independent
conversations: three bug fixes, each on its own branch and each reviewed on its own. Codex
supports this directly. The desktop app can start a chat in a Git worktree so it does not
disturb your local checkout, and cloud tasks each run in their own workspace (see
[where Codex runs](05-workspace-isolation.md#where-codex-runs)).

Treat each one as a separate work item with its own run card. You are the reconciler: nothing
merges itself.

## Execution strategy

Inside one thread, two things are worth deciding in advance. They are independent of each other,
and most tasks need neither.

### Checkpoints: where does the run pause?

A verification checkpoint is a named evidence condition: when it passes, the session proceeds
within its existing authority. An approval boundary is a named decision reserved for the owner;
the session stops there and asks. Do not turn a passing check into an owner approval by default.

| Use | When |
| --- | --- |
| No checkpoints (default) | A mistake would be caught by the final checks and is cheap to undo |
| Approve the plan first | The approach is open, or you want to see the route before any file changes |
| Verify at named points | A later step should not happen unless an earlier one worked, such as running a data migration before switching code to use it |

For "approve the plan first", Codex has Plan mode. The vendor's
[best practices](https://learn.chatgpt.com/guides/best-practices) guide describes it as letting
Codex gather context, ask clarifying questions and build a plan before implementation; toggle it
with `/plan`.

For named points, write them into the prompt as conditions with evidence: "after the migration
is written, show it applying and rolling back on the test database; if both pass, continue
within the authorized scope". A checkpoint
without stated evidence is only a pause. When what follows a pause is one action you want to
approve yourself, make it a [surgical gate](#surgical-gate-one-named-action-waits) instead.

### Unit of work: is there a list?

Some tasks are one piece of work. Others are the same small piece of work many times: the same
edit at each call site, the same fix in each package.

| Use | When |
| --- | --- |
| The whole task (default) | The work is one connected change |
| One item at a time | The items are alike, do not depend on each other, and each has its own check |

When there is a list, say what the item is, what check applies to each one, and ask for the
result per item. The report should let you point at the items that failed.

### Goal mode

For long work, Codex offers Goal mode: the vendor's [long-running work](https://learn.chatgpt.com/docs/long-running-work)
page says the goal text "becomes both the first prompt and the completion criteria", and
recommends writing the outcome, the constraints and the verification into it. That is the same
shape as a master brief's task, boundaries and proof. If you use `/goal`, put the brief's
`<proof>` and `<stop_and_ask>` content into the goal, not only the outcome.

### Order and grouping of tool calls

You rarely need to say anything about this. If an order matters for a reason the model cannot
see, state the order and the reason. Three rules hold either way:

- **Group only independent, read-only work.** Reading several files at once is fine. A change
  whose next step depends on the result of the last one runs one step at a time, and so does
  anything that needs a judgement about governance or safety.
- **Keep output bounded and attributable.** A combined command that prints thousands of lines,
  or mixes the results of several checks, makes failures harder to see.
- **Do not promise speed.** Fewer requests are a plausible benefit of grouping. Faster or better
  results are not established by it, so do not set a call limit or claim one.

## Packaging: how much one brief carries

### Master: the whole task in one brief

The default is one brief that carries the task from investigation through the change, the
checks, the fixes the checks call for, and the final report. Prefer it to a chain of small
prompts that each ask for the next step, once you know the outcome, the scope and the proof.
This holds for a one-line fix as much as for a week of work: a small task is a one-stage master
brief, not a different kind of prompt.

A master brief needs a clear result, a clear scope and done conditions you can state. If one of
those is missing, that is a reason to stop and ask, not a reason to split the task into smaller
prompts.

Inside a master brief, the session:

- establishes context once and reuses what it has verified, instead of rediscovering it;
- does not return a plan for approval when the mode is change; it plans as much as the risk
  requires and carries on;
- works through ordinary failures (see [keep going](07-fallback-and-escalation.md#keep-going-obstacles-and-blockers));
- stops only at a real boundary: a stop-and-ask trigger, a sandbox or approval boundary, or a
  named gate;
- ends with one report that stands on its own.

"Master" here is a way of packaging a task. It is not a reason to add agents: a master brief
runs in one thread unless the run card says otherwise.

### Surgical gate: one named action waits

Some tasks contain one action that you want to approve yourself before it happens: the first
change to an authorization check, a migration on real data, a deletion that cannot be undone. A
surgical gate names that action inside the master brief. The rest of the task proceeds as usual.

| A gate | Write it as |
| --- | --- |
| Names one action | "G1: apply migration 0042 to the staging database", not "G1: the database work" |
| States the evidence the session shows first | The analysis, the failing test, the rollback it has prepared |
| States the approval wording | "Approved: G1, apply migration 0042 to staging" |
| Lets independent work continue | Tests, documentation and rollback scripts usually do not depend on the gated step |
| Runs the gated part one step at a time | Each step checked before the next; a failed step undone and reported |

Three things a gate is not:

- **Not an approval.** Writing the gate into the brief does not authorize the action. Your reply
  does, and only for the action it names.
- **Not a fallback for an unclear task.** If you cannot name the action, the task is not ready.
  Run it in propose mode, or in Plan mode, first.
- **Not a way to split routine work.** A brief that gates every step of an ordinary change
  produces many interruptions and no extra safety. Gate the action that is expensive to get
  wrong, and nothing else.

A Codex approval prompt is not a gate either. When the sandbox stops a command and Codex asks to
run it with more access, you are approving one command. A gate is about the task: it can guard
an action the sandbox would allow, such as editing an authorization check inside the workspace.
The [gated change](../templates/gated-change.md) brief is built around one gate on a risky
surface.

## Recording the decision

```text
Packaging:     master
Topology:      subagents (2, read-only: one maps call sites; one reviews the final diff)
Checkpoints:   none
Unit of work:  each call site, checked by the type checker and that file's tests
```

A reader should be able to tell from those lines how much the brief carried, how many threads
ran, what each was for, where the run paused, and what was checked item by item.
