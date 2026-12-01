# Codex Execution Playbook

A decision framework and prompt-template kit for running coding tasks with OpenAI Codex: the CLI,
the IDE extension, the desktop app and cloud tasks. It helps you choose a model, a reasoning
effort, a sandbox and an approval policy on purpose, bound what a session may touch and release,
keep it working through ordinary obstacles without crossing those bounds, and get back a result
you can verify.

It is written for developers and small teams who already use Codex on real repositories and want
runs that are predictable and easy to review. It addresses the usual failure modes of agent-written
changes: a model or effort chosen by habit, permissions wider than the task, a session that stops
at the first error or works around a boundary, a "done" that nothing checked, and work that cannot
be picked up from where it stopped.

> **Unofficial, and an architectural case study.** This project is not affiliated with, endorsed
> by, or certified by OpenAI. Its recommendations are the author's, not OpenAI requirements. It
> generalizes practices from private engineering work and was drafted with AI assistance. It does
> not describe, name or quantify any private system, and it contains no measured results.

## The idea

Every run involves eight decisions and four boundaries. Most problems with agent-written changes
trace back to one of them having been left implicit.

| Decision | Default | Where it lives |
| --- | --- | --- |
| **Model** | The Everyday tier | Applied in the tool |
| **Effort** | The level your client selects, recorded explicitly | Applied in the tool |
| **Speed** | Standard | Applied in the tool |
| **Environment** | A worktree or feature branch on your machine | Applied in the tool |
| **Sandbox and approvals** | `workspace-write`, `on-request`, reviewed by you | Applied in the tool |
| **Topology** | One agent thread | Run card and prompt |
| **Strategy** (checkpoints, unit of work) | No checkpoints; the whole task | Run card and prompt |
| **Packaging** (master or surgical) | One brief carries the whole task to the final report | Run card and prompt |

| Boundary | The question it answers |
| --- | --- |
| **Scope** | What may change, what must not, and how freely may it be restructured? |
| **Authority** | Look, propose or change? What needs asking first? Commit, push, release? |
| **Proof** | What observable result means "done"? |
| **Exit** | When to stop and ask; when to keep going; what happens on a miss; what the report contains |

The playbook gives each one a default, a reason to move off the default, and a place on a
one-screen **run card** that travels with the prompt. Two ideas run through all of it: a model's
capability is not the session's authority, and the sandbox and approval policy enforce part of
that authority but never replace writing it down.

## Quick start

**Five minutes, no installation:**

1. Find your task in the [eight common tasks](docs/00-overview.md#choosing-a-configuration-eight-common-tasks)
   and read the [quick reference](docs/quick-reference.md).
2. Copy the [run card](templates/run-card.md) and fill it in.
3. Copy the [quick prompt](templates/quick-prompt.md) for routine work, the
   [execution prompt](templates/execution-prompt.md) for anything consequential, or the
   [gated change](templates/gated-change.md) for a risky surface you want to approve step by
   step.
4. Set the model, effort, sandbox and approvals in Codex, send the prompt, and check the result
   against the [verification](docs/06-verification.md) rung you asked for.
5. Compare with a [worked example](examples/README.md).

**As a Codex skill**, so Codex can draft the run card and prompt for you:

```bash
git clone https://github.com/Donovanfitch-dev/codex-execution-playbook.git
mkdir -p ~/.agents/skills
cp -R codex-execution-playbook/skill/execution-brief ~/.agents/skills/
```

Then ask Codex to "prepare an execution brief" for a task. The skill drafts only. It does not
start the task or change your session's settings. To install it for one repository instead, copy
the folder to that repository's `.agents/skills/`.

**As a single file**, to read offline or attach as context:
[dist/codex-execution-playbook.md](dist/codex-execution-playbook.md).

**As standing rules for a repository:** paste the [AGENTS.md snippet](templates/agents-md-snippet.md)
into your repository's `AGENTS.md`.

## What is inside

| Path | Contents |
| --- | --- |
| [docs/00-overview.md](docs/00-overview.md) | The eight decisions, the four boundaries, the eight common tasks, and the ground rules |
| [docs/01-model-selection.md](docs/01-model-selection.md) | **Model selection decision guide**: model, reasoning effort, Max and Ultra, speed |
| [docs/02-topology-and-strategy.md](docs/02-topology-and-strategy.md) | **Execution topology, strategy and packaging guide**: single thread, subagents, parallel tasks; Plan and Goal modes; master briefs and surgical gates |
| [docs/03-prompt-construction.md](docs/03-prompt-construction.md) | How to build a prompt that states outcome, proof and its whole authority; keeping `AGENTS.md` and skills current |
| [docs/04-authority-and-safety.md](docs/04-authority-and-safety.md) | Task modes, scope and ownership, what may proceed without asking, the sandbox and approval policy as enforcement, release steps |
| [docs/05-workspace-isolation.md](docs/05-workspace-isolation.md) | Local, worktree and cloud environments; cross-repository work; sessions, resume, fork and handoffs |
| [docs/06-verification.md](docs/06-verification.md) | A verification ladder, check results, and independent review with `/review`, a fresh chat or `codex exec` |
| [docs/07-fallback-and-escalation.md](docs/07-fallback-and-escalation.md) | Keeping going through obstacles but not blockers; classifying a miss; escalating one step at a time |
| [docs/08-completion-and-release.md](docs/08-completion-and-release.md) | Progress updates, the completion report and release steps |
| [docs/quick-reference.md](docs/quick-reference.md) | Everything above on one page |
| [docs/model-data.md](docs/model-data.md) | Dated snapshot of current models, effort levels, speed and Codex settings, with sources |
| [templates/](templates/README.md) | Nine copy-ready templates |
| [examples/](examples/README.md) | Seven worked examples on fictional repositories |
| [skill/execution-brief/](skill/execution-brief/SKILL.md) | The Codex skill |
| [dist/](dist/codex-execution-playbook.md) | The single-file edition, generated from the above |

Chapters 00 to 08, the quick reference and the model data together are the framework reference.

## Examples

| Example | Configuration it demonstrates |
| --- | --- |
| [Routine coding task](examples/01-routine-coding-task.md) | Everyday tier at low effort; four-line prompt |
| [Bounded feature implementation](examples/02-bounded-feature-implementation.md) | A master brief inside existing structure |
| [Complex debugging across services](examples/03-complex-debugging.md) | Investigate mode, read-only sandbox, two read-only subagents |
| [Architectural reconciliation](examples/04-architectural-reconciliation.md) | Architecture ownership inside a named boundary |
| [Security-sensitive change](examples/05-security-sensitive-change.md) | One surgical gate on authentication code |
| [Independent verification](examples/06-independent-verification.md) | A fresh, read-only, non-interactive review |
| [Session continuation](examples/07-session-continuation.md) | A handoff note and a fresh chat instead of resume or fork |

Each has a filled-in run card, a complete prompt, validation criteria, the shape of a complete
report, and a note on what would change the recommendation.

## How current is the model information

Model names, reasoning levels, speed options and product settings change often, so they live in
one file, [docs/model-data.md](docs/model-data.md), with a verification date and a link to the
OpenAI page each fact came from. The chapters and templates use tier names instead, and a CI check
fails if a versioned model name, in any letter case, or a price
appears anywhere else.

Treat that file as a snapshot. Before a decision depends on it, check the vendor page and your own
environment; the [model selection guide](docs/01-model-selection.md#verify-before-you-depend-on-it)
shows how.

## Status and limits

Checked on every push by CI, by `scripts/check.py` and the unit tests:

- Internal links and heading anchors resolve.
- Every template has a copy block. Every example is complete, has no unfilled placeholders, and
  contains every run card field. Each prompt in an example follows the blocks of a template, and
  the example names that template.
- Every fenced block in every document, except mermaid diagrams, is checked as a prompt. A
  prompt with an authority block must have all three (`<boundaries>`, `<stop_and_ask>`,
  `<persistence>`) and every fixed sentence, whatever the surrounding text says; it may add only
  pause triggers to `<stop_and_ask>`, and may not change `<persistence>`. Its release-permission
  line is a closed field: "no", or "yes" with a named target, never force or "any", production
  only behind a gate, and the same decisions and targets as the example's run card. No other
  block in an example may ask for a step the run card does not grant.
- Prohibited actions (force-push, skipping checks, using or exposing credentials, bypassing
  permission controls, unapproved production deploys, external messages, scope expansion,
  overriding the brief) appear in prompts only in restricted form, and the prose never permits
  or recommends them. Reviewed exceptions are listed in the checker; each covers one whole
  sentence and one rule, and must keep matching.
- No credential formats, plain or base64-encoded, no private or temporary paths, no unlisted
  repository of this project's owner, and no personal email address appear in any text file,
  the checker included. Only the generated release output in `dist/release/` is skipped.
- Versioned model names, in any letter case, and prices appear only in the model data file and
  the examples.
- The single-file edition, the skill's reference files and its license notice match their
  sources. The distributed copies are also checked themselves: the single-file edition and the
  skill's templates keep every prompt and safety clause of their sources, and the single-file
  edition names its author and license. Release assets build from the committed tree, the
  same commit gives the same bytes, and CI checks the built assets (the single file and both
  archives) the same way.
- Regression fixtures: 43 deliberate weakenings of the templates, examples, skill, documents,
  build and checker, each of which must be detected, and 9 legitimate changes, each of which
  must pass; and a release build whose packaging drops a safety clause, which must be detected.
- Markdown lint.

These are checks of wording and structure. They catch the weakenings they were written for and
close variants of them; they cannot read meaning, so they do not prove that a prompt is safe, and
a determined rewording can pass them. Read the prompt.

Checked by hand at release time: external links, and the model data against the vendor pages.

Not done, and not claimed:

- **No benchmarks.** The suggested models, effort levels and settings are reasoned starting
  points drawn from the vendor's guidance and this playbook's method. Nothing here was measured
  against alternatives, and none of it is validated on your workload.
- **The examples are illustrative.** The repositories are fictional, so their prompts have not
  been run against real code.
- **The skill is checked for format, not for output quality.** Its files follow the documented
  skill layout; the briefs it drafts have not been evaluated.
- **Codex specifics age.** Commands, flags and settings are cited to the vendor documentation as
  of the verification date, and were spot-checked against one CLI version.

## Companion playbook

The [Claude Execution Playbook](https://github.com/Donovanfitch-dev/claude-execution-playbook)
applies the same method to Claude and Claude Code. Each playbook stands on its own; neither needs
the other.

| Shared across both | Specific to each provider |
| --- | --- |
| The decisions are independent: model, effort, speed, topology, strategy and packaging | Model lineups, tier mapping (three tiers here, four there), effort levels and their defaults |
| Capability is not authority; authority is written in the prompt | How enforcement is applied: Codex sandbox modes, approval policies and rules; Claude Code permission modes, rules and hooks |
| Scope, ownership, ask-first actions, release steps | Delegation surfaces: Codex subagents and Ultra; Claude Code subagents and workflows |
| Keep going through obstacles; leave deliberate blockers alone | Standing instructions: `AGENTS.md` and skills; `CLAUDE.md` and skills |
| Proof before "done"; one result per check; reports for a reader who was not there | Session tools: worktrees, resume, fork, cloud tasks |

If you work with both, keep one run card format and one set of boundaries for your team, and let
only the session settings and the enforcement mechanism change with the tool.

## Related repositories

- [llm-routing-gateway](https://github.com/Donovanfitch-dev/llm-routing-gateway): the same subject
  as running code. Policy-based model routing with explained decisions, fallbacks and replay
  testing. Neither depends on the other.
- [governed-agent-systems](https://github.com/Donovanfitch-dev/governed-agent-systems): design
  notes on agents that are allowed to act.

## Development

The modular documents are the only source. The single-file edition and the skill's reference
files are generated. The scripts need Python 3.10 or later and nothing else. The lint step needs
Node.js and network access.

```bash
python3 scripts/build.py                  # regenerate dist/ and the skill reference files
python3 scripts/build.py --check          # fail if a generated file is stale
python3 scripts/check.py                  # links, examples, prompts, authority, hygiene, model names
python3 -m unittest discover -s tests     # unit tests for the build helpers
npx --yes markdownlint-cli2@0.24.0        # Markdown lint
python3 scripts/check.py --external       # also request every external URL
python3 scripts/build.py --package        # release assets from the committed HEAD, to dist/release/
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to update the model data and
[RELEASING.md](RELEASING.md) for the release procedure. Changes are listed in
[CHANGELOG.md](CHANGELOG.md).

## License

| Files | License |
| --- | --- |
| Text: `docs/`, `examples/`, this README, `CHANGELOG.md`, `CONTRIBUTING.md`, `RELEASING.md`, the reference copies of `docs/` in the skill folder, and the Reference and Examples parts of the single-file edition | [CC BY 4.0](LICENSE) |
| Templates, skill and tooling: `templates/`, `SKILL.md` and the templates copy in the skill folder, the Templates part of the single-file edition, `scripts/`, `tests/`, `.github/` and the configuration files | [MIT No Attribution](LICENSE-TEMPLATES). Copy a template into your own prompts without attribution |

The skill folder carries its own [license notice](skill/execution-brief/LICENSE.md), so a copy of
the folder, or the skill archive, keeps its licenses.

Short quotations from OpenAI's documentation are attributed where they appear. "OpenAI", "Codex"
and "ChatGPT" are trademarks of OpenAI.
