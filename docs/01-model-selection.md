# Model selection decision guide

This chapter covers three settings that are easy to blur together: which **model** runs, how much
**reasoning effort** it applies, and which **speed** serves it. Current names and the levels each
model offers are in [model data](model-data.md); this chapter uses tier names so it does not go
stale with each release.

## What the vendor documents

OpenAI's [model selection](https://learn.chatgpt.com/docs/model-selection) guide says to start
most Codex tasks on its everyday model, to choose its strongest model for complex projects, and
to use its most efficient model for small, repeatable tasks. It treats its guidance as "a
starting point": compare models and reasoning settings on the same inputs, "keep the lightest
setting that meets your quality bar", and revisit your settings whenever a new model comes out.

The [best practices](https://learn.chatgpt.com/guides/best-practices) guide adds a rule of thumb
for reasoning effort: low for faster, well-scoped tasks; medium or high for more complex changes
or debugging; extra high for long, agentic, reasoning-heavy tasks.

The rest of this chapter is this playbook's recommendation layered on top of that guidance,
except where a sentence names a vendor page.

## Choosing a starting model

Work through the questions in order and stop at the first "yes".

| # | Question | If yes, start with |
| --- | --- | --- |
| 1 | Is this a narrow, repeated task where you know exactly what a good result looks like: extract, classify, apply one mechanical edit, summarize a log? | **Light** |
| 2 | Does the task need sustained reasoning across code you do not know well: tracing a bug across services, competing explanations, security reasoning, architecture? | **Advanced** |
| 3 | Anything else: fixing a bug, adding a feature in existing structure, reviewing a pull request, revising code after review | **Everyday** |

```mermaid
flowchart TD
    A[New task] --> B{Narrow, repeated,<br/>result well defined?}
    B -- yes --> L[Light tier]
    B -- no --> C{Sustained reasoning<br/>across unfamiliar code?}
    C -- yes --> V[Advanced tier]
    C -- no --> E[Everyday tier]
```

Notes on the chooser:

- **The default is the Everyday tier.** The vendor's guidance starts most tasks there, and so
  does this playbook. When you cannot answer the questions, use it.
- **Question 2 is about the reasoning, not the size.** "This task touches forty files" is a
  [unit of work](02-topology-and-strategy.md#unit-of-work-is-there-a-list) question. "Nobody knows
  why this fails" is a reasoning question.
- **Some models are specialists.** The current lineup includes a model the vendor recommends for
  visual reasoning and computer use. It is outside the three coding tiers; see
  [model data](model-data.md).
- **Compare by finished task, not by rate.** A stronger model can finish in fewer turns, which
  offsets part of its higher usage rate. See the vendor's
  [pricing](https://learn.chatgpt.com/docs/pricing) page for how your plan counts usage.

## Effort

Reasoning effort is a setting within one model. The vendor's [models](https://learn.chatgpt.com/docs/models)
page says it "guides how much work the model puts into thinking through your request", that higher
effort "can improve results for complex tasks, but it takes longer and uses more tokens", and that
you should start with the default effort and increase it when the task needs deeper planning or
analysis. It tracks how hard the reasoning is. It does not track how many files are involved.

| Level (config value) | Use it when |
| --- | --- |
| `low` | The task is well scoped and a wrong result is cheap to detect |
| `medium` | The task is clearly specified and a test will catch a wrong result; most everyday coding |
| `high` | The reasoning is hard, or a wrong result would be expensive to find later |
| `xhigh` | Long, multi-step work that needs testing and revision along the way, where you have seen `high` fall short |
| `max` | The hardest single problems, after a measured shortfall at `xhigh`, when depth matters more than time or usage |

The app and the IDE extension label the levels differently from the config values (for example,
**Light** in the app is `low` in configuration); [model data](model-data.md) has the mapping. The
levels on offer depend on the model and the client, so check `/model` before writing one on the
run card.

### Ultra is a topology decision

The same picker offers **Ultra**. The vendor documents it as using subagents "to handle separate
parts of a complex task in parallel", and its [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
page says that with Ultra, delegation becomes proactive: the model can decide on its own to start
subagents. That is a change of [topology](02-topology-and-strategy.md), not just more reasoning.
If you choose it, write both on the run card: the effort level, and "subagents, proactive". The
vendor's own guidance is that "most tasks do not need Max or Ultra".

### Calibration rules

1. **Start at the level your client selects** for the model, and record it explicitly so a
   changed default cannot move you silently. Where the vendor names a different starting level
   for a model, [model data](model-data.md) records it.
2. **Step down when the check is strong.** If a failing result is caught by something that runs,
   try one level lower and keep it if quality holds.
3. **Step up one level at a time, on evidence.** A specific miss ("skipped the migration test",
   "stopped before the second service") is evidence. Task size is not.
4. **Retune when the model changes.** A level tuned on one model is untested on its successor.
5. **Consider running low and re-running the failures higher**, but only where a wrong first pass
   is detectable, cheap to undo, and has not changed anything outside the workspace.

### What effort does not do

- **It does not replace a definition of done.** The vendor's prompting guide for its current
  models (see [model data](model-data.md#vendor-prompting-guidance)) notes that higher effort can help a model stick with a long task through the final checks, and
  in the same breath tells you to say what counts as finished. Effort without a proof gives you a
  longer path to an unchecked result.
- **It does not grant anything.** A higher level, Max or Ultra changes reasoning or topology. It
  never changes what the sandbox allows or what the task may release.

## Speed

Codex offers faster serving modes. The vendor's [speed](https://learn.chatgpt.com/docs/agent-configuration/speed)
page describes **Fast** and **Ultrafast** as generating tokens faster than **Standard** on the same
model while using more of your plan's allowance or credits. Which models and plans support each
mode, and whether it is available in the CLI and the IDE extension, varies; see
[model data](model-data.md#speed).

- Default to Standard.
- Choose a faster mode when a person is waiting on each response and the extra usage is worth it
  to them.
- Speed changes how quickly tokens arrive. It does not add reasoning depth, so it never
  substitutes for effort, and it never changes what the session is allowed to do.

## Verify before you depend on it

Before a run card names a model, an effort level or a speed, confirm your environment actually
offers it. In the CLI:

```text
/model           choose a model and its reasoning effort; "More reasoning..." lists Max and Ultra where supported
/status          inspect the current session state, including the directories in the workspace
/debug-config    print the configuration layers and policy requirements in force
/permissions     show or change the active sandbox and approval settings
```

From a shell, `codex --version` reports the client version. In the desktop app and the IDE
extension, the model and effort picker sits beneath the composer.

Record what you checked and when on the run card's `Availability` line. If the model you wanted
is not available, pick the nearest tier deliberately and write that down too; do not let a silent
substitution stand in for a decision. Workspace administrators can control which models are
available, and plan tiers change what a picker shows.

## Mixed-model runs

When a run uses subagents, each one can run on a different model and effort. The vendor's
[subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) page says a subagent
inherits the parent's model and reasoning effort unless a spawn request, an `[agents]` default in
`config.toml` or a custom agent definition sets them.

- An orchestrating thread that plans and reconciles can sit on the Advanced tier.
- Workers that read, collect or apply a mechanical change can sit one tier lower.
- A reviewer should be at least as capable as the author, because its job is to catch what the
  author missed.

Before building a multi-model arrangement, measure the simpler option first: one model at a
lower effort level. It is one configuration to maintain instead of several.

## Common mistakes

| Mistake | What to do instead |
| --- | --- |
| Raising effort because the task touches many files | Many similar edits are a [unit of work](02-topology-and-strategy.md#unit-of-work-is-there-a-list) question |
| Choosing Ultra because the task is important | Ultra adds subagents; apply the [independence test](02-topology-and-strategy.md#the-independence-test) first |
| Moving to Max because a run failed once | Classify the miss first, see [fallback](07-fallback-and-escalation.md) |
| Copying last quarter's effort setting to a new model | Re-test; a level does not mean the same thing on every model |
| Writing a model name into a long-lived policy document or `AGENTS.md` | Reference a tier and keep the name in one dated place |
| Assuming a documented feature is enabled for your plan or workspace | Check the environment, then record the check |
