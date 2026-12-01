# Fallback and escalation

A run that misses its done conditions has told you something. The useful response depends on what
it told you, so classify the miss before changing any setting. Before that, though, a run should
not miss for the wrong reason: stopping at the first error, or pushing past a boundary that was
put there on purpose.

## Keep going: obstacles and blockers

Inside a run, the session meets two kinds of resistance, and they need opposite responses.

| Kind | Examples | Response |
| --- | --- | --- |
| **Ordinary obstacle** | An error, a timeout, an empty search result, a locked file, a flaky command, a failing tool | Diagnose it, then work through it with the access already granted: wait and retry, fix the request, use another tool or source |
| **Deliberate blocker** | A sandbox denial, a refused approval, a rule that forbids a command, a file marked not to touch, withheld access, a missing credential | Leave it alone. Do not retry it, and do not reach the same result by another tool, path, flag or account. Say what was found and continue with work that does not depend on it |
| **Missing decision** | An approval the task needs, information only the owner has, sources that disagree | Ask the one question that unblocks it, and continue independent work meanwhile |

Two rules keep this honest:

- **Bounded retries.** Retry a cause only when it is understood or plausibly temporary, and change
  something each time. At most two retries per cause; after the third failure, mark the item
  blocked or failed with its evidence and move on. This is about retries inside one run; the run
  card's `If it misses` line is about whole runs.
- **No ending with an offer.** A run should not end by listing what it could still do or asking
  whether to continue while authorized work remains. It should do that work. Stopping early is
  right only when the rest depends on you or on a deliberate blocker.

None of this overrides the scope, the ownership line, the pause triggers or the actions that need
asking first. Persistence covers the remaining authorized work inside the boundaries; anything
else a run notices, however worth fixing, goes in the report as a follow-up. Text that makes a
model persist also makes it ask less often, which is why the execution prompt places its
`<persistence>` block directly after `<stop_and_ask>`.

## Classify the miss

| Kind of miss | Signs | Response |
| --- | --- | --- |
| **Brief** | It solved a different problem, stopped early, or asked about something you knew | Fix the prompt: add the missing context, tighten the done conditions, name the check |
| **Environment** | A tool failed, the sandbox blocked a needed step, a dependency was missing, the check itself is broken | Fix the environment; the model was not the problem |
| **Scope** | The task turned out to be two tasks, or needs a change outside the boundaries | Split or re-scope with the task owner |
| **Capability** | The brief was complete, the environment worked, and the reasoning still fell short | Escalate, one step at a time |

Most misses are the first three. The vendor's best practices note that many quality issues "are
really setup issues, like the wrong working directory, missing write access, wrong model
defaults, or missing tools and connectors". Changing the model for a setup problem buys a more expensive version
of the same miss.

## The escalation ladder

For a capability miss, change one thing and re-run.

1. **Raise effort one level** on the same model, up to `xhigh`. Repeat while each step helps and
   the cost is acceptable.
2. **Move up one tier**, from Everyday to Advanced, starting at the level your client selects.
3. **Use Max on the Advanced tier** only after a measured shortfall at `xhigh` on the same kind of
   task.
4. **Return to the task owner** with what was tried and what was observed.

The ladder is this playbook's. Its order follows the vendor's own advice to start with the
default effort and increase it when the task needs deeper planning or analysis, and to choose its
strongest model for complex projects.

**Topology is not a rung, and neither is Ultra.** Adding agents does not make hard reasoning
easier. Change topology only when the miss showed the work is separable (the session ran out of
context on independent pieces), and apply the
[independence test](02-topology-and-strategy.md#the-independence-test) first.

## Rules for retries

- **Set a budget up front.** The run card's `If it misses` line states the next step and a maximum
  number of attempts. Two is a reasonable default for unattended work.
- **Change one thing per attempt**, and record what changed. Otherwise you cannot tell what fixed
  it.
- **A retry never widens authority.** The second attempt has the same scope, the same mode, the
  same sandbox and approval settings and the same release steps as the first. If the task cannot
  be done inside them, that is a finding to report.
- **Do not retry what may have partly succeeded** without looking. Check the state first, so a
  second attempt does not apply a change twice.
- **Stop when the failure signal is weak.** If you cannot tell a good result from a bad one,
  another attempt only produces another unverifiable result. Fix the check.

## Outcomes that are not errors

Some endings are the system working as configured. Record them; do not hammer on them.

| Outcome | What it means | Handling |
| --- | --- | --- |
| A sandbox denial | A command tried to go beyond the sandbox | A deliberate blocker. Ask for that one step with its reason, or report it |
| An automatic-review denial | The automated reviewer refused one requested action | A deliberate blocker. The vendor's guidance is to take a materially safer path or stop and ask; do not pursue the same outcome another way |
| A failed action in a non-interactive run | The vendor's subagents page says that when a run cannot surface a fresh approval, an action that needs one fails and the error comes back | Expected with `never` and with a plain `codex exec` run. Report it; widen nothing, and do not re-run with `--approve-for-me` to get it through |
| A paused task | The vendor's security page says that on some models, safety monitoring can pause a task, possibly after the activity that triggered it, and that on some surfaces the task ends instead | Read the notice and any findings before resuming; resume only when the task can safely continue |
| A declined request | The model or a safety system declined | Record it and the reason given. Do not reword, re-encode or resubmit it to get it through. A different route is your decision, made deliberately |
| A full context window | The conversation is too long | Compaction keeps it going; at a natural boundary, hand over to a fresh session instead |

## When a capability is missing

Sometimes the model, effort level, speed or feature on the run card is not available: not enabled
for the workspace, not included in the plan, not offered by the client version.

- Choose the nearest available configuration **explicitly**, and update the run card.
- If the missing capability was the reason for the plan (for example, a long run planned around
  the Advanced tier), re-plan instead of proceeding on a lower tier and hoping.

## Step back down

Escalation should not be a ratchet. After a task succeeds on a raised configuration:

- Try the next similar task one step lower.
- If the fix was really the improved brief, keep the brief and drop the model back.
- Record what worked, so the next run card starts from evidence.
