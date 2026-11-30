# Overview: the decisions behind every run

When you hand a coding task to Codex, a set of decisions gets made whether or not you make them
on purpose: which model runs, how much it reasons, where it runs, what the sandbox lets it touch,
when it must stop for your approval, whether one agent thread or several do the work, and what
counts as finished. Left implicit, those decisions default to whatever the session or the config
file happened to say, and the result is hard to review afterwards.

This playbook makes each decision explicit, gives a default and a reason to move off it, and
records the outcome on a short **run card** that travels with the prompt.

## Eight decisions

Five are **session settings**. Whoever starts the session applies them in the tool: with `/model`
and `/permissions` in the CLI, the pickers beneath the composer in the desktop app and the IDE
extension, flags such as `--model` and `--sandbox`, or `config.toml`. A prompt cannot change
them for its own session.

| Setting | The question it answers | Default | Chapter |
| --- | --- | --- | --- |
| Model | How much judgment does the task need? | The Everyday tier | [Model selection](01-model-selection.md) |
| Effort | How deeply should the model reason and check its own work? | The level your client selects for that model | [Model selection](01-model-selection.md#effort) |
| Speed | Is a person waiting on the output? | Standard | [Model selection](01-model-selection.md#speed) |
| Environment | Where does the work run: your checkout, a worktree, or a cloud task? | A worktree or a feature branch on your machine | [Workspace isolation](05-workspace-isolation.md#where-codex-runs) |
| Sandbox and approvals | What can commands touch, and when must Codex stop and ask? | `workspace-write` with `on-request` approvals, reviewed by you | [Authority and safety](04-authority-and-safety.md#sandbox-and-approvals-enforcement-not-permission) |

Three make up the **run plan**. You decide them up front, write them on the run card, and also
state them in the prompt, because the model carries them out.

| Plan | The question it answers | Default | Chapter |
| --- | --- | --- | --- |
| Topology | Does the work split into independent pieces? | One agent thread | [Topology and strategy](02-topology-and-strategy.md) |
| Strategy (checkpoints, unit of work) | Where does the run pause, and is it working through a list? | No checkpoints; the whole task | [Topology and strategy](02-topology-and-strategy.md#execution-strategy) |
| Packaging (master or surgical) | How much of the work does one brief carry, and which single action must wait for your approval? | Master: the whole task, to the final report | [Packaging](02-topology-and-strategy.md#packaging-how-much-one-brief-carries) |

## Four boundaries

These go into the prompt, because the model has to act on them.

| Boundary | The question it answers | Chapter |
| --- | --- | --- |
| Scope | What may change, what must not, and how freely may the session restructure? | [Authority and safety](04-authority-and-safety.md#scope) |
| Authority | May it only look, propose, or change things? What needs asking first? May it commit, push or release? | [Authority and safety](04-authority-and-safety.md) |
| Proof | What observable result means the task is done, and which checks show it? | [Verification](06-verification.md) |
| Exit | When does it stop and ask, when does it keep going, and what does the report contain? | [Fallback](07-fallback-and-escalation.md), [Completion](08-completion-and-release.md) |

[Prompt construction](03-prompt-construction.md) turns the plan and the boundaries into a
prompt, and [Workspace isolation](05-workspace-isolation.md) covers the Git state and the
sessions the work runs in.

## Choosing a configuration: eight common tasks

Start from the row that matches your task, then adjust with the chapters. These are reasoned
starting points drawn from the vendor's guidance and this playbook's method, not measured
results.

| Task | Model and effort to start | Sandbox and approvals | Plan | Template | Example |
| --- | --- | --- | --- | --- | --- |
| Routine coding: known path, one obvious check | Everyday at `low` or `medium`; Light for narrow, repeated sub-tasks | `workspace-write`, `on-request` | One thread, master | [Quick prompt](../templates/quick-prompt.md) | [1](../examples/01-routine-coding-task.md) |
| Bounded implementation: a feature inside existing structure | Everyday at `medium` | `workspace-write`, `on-request` | One thread, master | [Execution prompt](../templates/execution-prompt.md) | [2](../examples/02-bounded-feature-implementation.md) |
| Complex debugging: cause unknown, crosses components | Advanced at `high` | `read-only` until the cause is shown, then `workspace-write` | One thread; reproduce before fixing | Execution prompt, investigate then change | [3](../examples/03-complex-debugging.md) |
| Architectural change: structure inside a named boundary | Advanced at `high` | `workspace-write` in a dedicated worktree | One thread, master, architecture ownership | Execution prompt | [4](../examples/04-architectural-reconciliation.md) |
| Security-sensitive change: who may do what, stored data | Advanced at `high` | `workspace-write`, `on-request`, approvals reviewed by you | Master with a surgical gate | [Gated change](../templates/gated-change.md) | [5](../examples/05-security-sensitive-change.md) |
| Cross-repository work | Per repository | One session and one checkout per repository | Agree the interface first, then one work item per repository | Execution prompt, once per repository | See [workspace isolation](05-workspace-isolation.md#work-that-spans-repositories) |
| Long-horizon engineering | By difficulty, not duration: usually Everyday or Advanced at `medium` or `high` | `workspace-write` in a worktree | Master, with a handoff note at natural boundaries | Execution prompt, [handoff note](../templates/handoff-note.md) | [7](../examples/07-session-continuation.md) |
| Independent technical review | At least the author's tier, at `high` | `read-only`; a fresh session or a non-interactive run | Fresh session, review mode | [Review brief](../templates/review-brief.md) | [6](../examples/06-independent-verification.md) |

## Two ground rules

### 1. The decisions are independent

A stronger model is not a reason to add agents. A large task is not a reason to raise effort.
Parallel workers do not make an answer more correct. A brief that carries the whole task is not
permission to delegate, and a gated step is not a reason to lower effort. Decide each one on its
own evidence.

Codex bundles some decisions behind one control, so it pays to unbundle them on the run card.
The vendor's [models](https://learn.chatgpt.com/docs/models) page describes **Ultra** as going
"beyond a single-agent run": it "uses subagents to accelerate complex work". Choosing Ultra is a
topology decision as well as a reasoning one, so write both down. Likewise, the
[permission modes](https://learn.chatgpt.com/docs/permission-modes) page says that changing who
reviews approval requests "doesn't expand the sandbox", and the
[sandbox](https://learn.chatgpt.com/docs/sandboxing) page that sandboxing and approvals "are
different controls that work together". Record each.

Capability and authority are separate too. A model that can do more is not thereby allowed to do
more: what a session may touch, run, send or release comes from the task owner, and it is
written in the prompt and enforced, where possible, by the sandbox and approval settings.

### 2. Principles are stable; model facts are not

Which model is current, which reasoning levels it offers, what a plan includes and where a
feature is available all change, sometimes within weeks. This playbook keeps every such fact in
one dated file, [model data](model-data.md), and the chapters refer to three tier names instead:

| Tier | Role |
| --- | --- |
| Light | Focused, high-volume, clearly specified tasks where you know what a good result looks like |
| Everyday | Most coding work: editing code, fixing bugs, adding features; the vendor's suggested starting point |
| Advanced | The hardest end-to-end work: tracing a bug across services, architecture, security reasoning |

There is no fourth tier. In Codex, the step beyond the Advanced tier is more reasoning on the
same model (the higher effort levels), not a different model, and Ultra is a delegation choice.
The tier names and the mapping are this playbook's, not OpenAI's.

The snapshot in this repository is the least reliable source you have for what a model can do.
Current vendor documentation is better, and it tells you a capability exists. Only your own
environment tells you the capability is switched on for your plan, your workspace and your client
version, so look there before a run card depends on it.

## How to read the text

Two kinds of statement appear in these chapters.

- **Vendor facts** say what OpenAI documents and name the page. They were checked on the date
  shown in [model data](model-data.md) and can go stale.
- **Recommendations** are everything else. They are this playbook's opinion: illustrative
  defaults, not OpenAI requirements, and not validated on your workload.

If the task owner or the repository's own instructions say something different from this
playbook, follow them. This project is not affiliated with, endorsed by, or certified by OpenAI.

## Where to start

| If you want to... | Read |
| --- | --- |
| Use it in five minutes | [Quick reference](quick-reference.md), then copy a [template](../templates/README.md) |
| Pick a model and effort level | [Model selection](01-model-selection.md) |
| Set the sandbox and approvals | [Authority and safety](04-authority-and-safety.md#sandbox-and-approvals-enforcement-not-permission) |
| Decide whether to use subagents | [Topology and strategy](02-topology-and-strategy.md) |
| Write a prompt that holds up | [Prompt construction](03-prompt-construction.md) |
| See it applied | [Examples](../examples/README.md) |

## Terms

- **Run card**: the one-screen record of the decisions and boundaries for a task.
- **Operator**: the person (or script) that starts the session and applies its settings.
- **Work item**: one task with one objective, one repository and one definition of done.
- **Check**: something runnable whose result is pass or fail.
- **Miss**: a run that ended without meeting its done conditions.
- **Master brief**: a prompt that carries one task from investigation to the final report.
- **Surgical gate**: one named action inside a task that waits for the owner's specific approval.
- **Deliberate blocker**: a denial, a protected file, withheld access or a missing credential.
  Something to report, not something to work around.
- **Sandbox, approval policy**: Codex's two local controls. The sandbox limits what commands can
  touch; the approval policy decides when Codex stops to ask before crossing that limit.
