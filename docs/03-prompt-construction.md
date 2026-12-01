# Prompt construction

A good execution prompt answers the questions a capable engineer would ask before starting
someone else's task: what is the finished result, how will we know it worked, what do I need to
know that is not written down, what am I allowed to touch, when should I stop and ask, and what
do you want back.

## What the vendor recommends

OpenAI's [best practices](https://learn.chatgpt.com/guides/best-practices) guide suggests four
things in a Codex prompt: the **goal**, the **context** (which files, docs, examples or errors
matter), the **constraints** (standards, architecture, safety requirements, conventions) and
**done when** (what should be true before the task is complete). Its prompting guide for the
current models (linked from [model data](model-data.md#vendor-prompting-guidance)) adds one more: describe what you need as you would to a colleague who knows the project, then
tell Codex "what you'll look for when you review the work".

The templates in this playbook keep all of those and add the parts that make a run reviewable:
the authority, the stop conditions and the report.

## Principles

**State the outcome, not the activity.** "Investigate the login failures" describes motion.
"Find why logins fail for accounts created before the migration and report the cause with
evidence; do not change code" describes a result and a boundary.

**Say how it will be proven right after you say what it is.** If you cannot say how you would
check it, the task is not defined yet. The vendor's best practices put it the other way round:
Codex can run the loop of testing and checking for you, "but only if it knows what 'good' looks
like".

**Write down only what the model cannot find.** If the information is in the code and the model
would go and look, leave it out. What belongs in the prompt is the decision made in a meeting and
the constraint that lives in someone's head.

**Separate kinds of content.** The templates use XML-style tags (`<task>`, `<proof>` and so on)
to keep instructions, background and boundaries apart. OpenAI's Codex guidance does not require
any particular structure; the tags are for the reader as much as for the model. Consistency
matters more than the names.

**Put long material first and the ask last.** Paste specifications, upgrade notes or tickets above
the prompt, not inside it.

**Say each thing once.** A rule repeated in capitals competes with everything else you wrote. If
it must hold every time, a prompt is the wrong place for it; see
[authority and safety](04-authority-and-safety.md#prompts-are-not-enforcement).

## The run card and the prompt

A prompt cannot set its own model, effort, speed, sandbox or approval policy. Those are applied in
the tool by whoever starts the session. Everything else on the [run card](../templates/run-card.md)
is restated in the prompt, because the model has to act on it: the boundaries, and the run plan
(packaging, topology, checkpoints, unit of work).

Keep the two next to each other, for example the run card in the pull request description and
the prompt beneath it.

## Anatomy of an execution prompt

The [execution prompt template](../templates/execution-prompt.md) has seven blocks.

| Block | Carries | Write |
| --- | --- | --- |
| `<task>` | The finished result and the task mode | One or two sentences; the mode is investigate, propose, change or review |
| `<proof>` | The Proof boundary, and from Exit what to do when a check fails | Observable done conditions, the checks that show them, and the retry rule |
| `<background>` | What is not in the repository | Why it matters, what is already decided, what was found earlier, what to read first |
| `<boundaries>` | Scope, Authority and the run plan | May change, must not change, ownership, packaging, topology, checkpoints, unit of work, Git and release steps |
| `<stop_and_ask>` | From Exit, when to pause, and the rest of Authority | The triggers for pausing, the actions to ask about first, what an approval covers, and what never happens |
| `<persistence>` | From Exit, when not to pause | Work through ordinary obstacles, leave deliberate blockers, bounded retries, no ending with an offer to continue; all of it only for work inside the boundaries |
| `<final_report>` | From Exit, the report | Outcome and status first, then evidence, gaps and workspace state |

Notes on individual blocks:

- **`<proof>`: avoid conditions only you can judge.** "Clean code" is not checkable. "No new
  lint warnings; public function signatures unchanged" is. Match each check to the claim it
  supports: a build proves the code compiles, not that the bug is fixed.
- **`<background>`: say which source is right.** When the specification and the code disagree,
  name the one to believe, or say "pause and tell me". Otherwise the model picks one.
- **`<boundaries>`: write the release steps out even when they are all "no".** An explicit
  "commit no" reads differently from silence.
- **`<stop_and_ask>`: keep it short and real.** Name exact actions ("ask before deleting files
  you did not create"), not broad categories. The vendor's
  [prompting](https://learn.chatgpt.com/docs/prompting) page gives the same advice for
  boundaries in general: "Focus on the one or two boundaries that matter most."
- **`<persistence>`: pair it with `<stop_and_ask>`.** Text that tells the model to keep going
  makes it ask less often, so it must sit next to the rules that say when to ask anyway.

## Put the whole authority in the prompt

The session sees the prompt, the instruction files Codex loads, and the files it reads. It does
not see this playbook, your team's policy page or last week's conversation. So the prompt has to
state, in its own words, what may proceed without asking, what needs asking first, what an
approval covers, and what never happens. A line such as "follow our usual rules" gives the
session nothing to act on.

The execution prompt's `<stop_and_ask>` block is written to be that complete statement in about
fifteen lines. Keep its fixed sentences when you fill it in, and add task-specific triggers
below them. The sandbox and approval policy enforce part of it; the prompt states all of it.

## Size the prompt to the task

Not every task needs seven blocks.

| Task | Use |
| --- | --- |
| A routine, bounded change with an obvious check | The [quick prompt](../templates/quick-prompt.md): goal, scope, done when, report |
| A consequential or multi-step change | The full [execution prompt](../templates/execution-prompt.md) |
| A settled change to a risky surface, approved at a named step | The [gated change](../templates/gated-change.md) |
| A handoff to a subagent | The [subagent brief](../templates/subagent-brief.md) |
| A review by a fresh session | The [review brief](../templates/review-brief.md) |

A full template wrapped around a one-line fix adds reading time and nothing else.

## Model-specific tuning

Prompts are not fully portable across models. The vendor publishes prompting guidance for its
current models; read it for the model you use instead of relying on a summary here. When the
model behind a tier changes, revisit the prompts written for it, and the effort levels tuned on
it.

## Standing instructions: AGENTS.md

Rules that apply to every task in a repository belong in the project's instruction file, not in
each prompt. Codex reads `AGENTS.md`. The vendor's [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
page describes how it builds the instruction chain at the start of a run:

- a global file in your Codex home directory (`AGENTS.override.md` if present, otherwise
  `AGENTS.md`);
- then, from the project root down to the current directory, at most one file per directory
  (`AGENTS.override.md`, then `AGENTS.md`, then any configured fallback names);
- concatenated root first, so files closer to the current directory appear later and take
  precedence;
- up to a combined size set by `project_doc_max_bytes`, 32 KiB by default, after which Codex
  stops adding files.

Two consequences follow. Keep the files short: the vendor's own advice is that "a short,
accurate `AGENTS.md` is more useful than a long file full of vague rules". And because files are
added root first until the limit is reached, an over-long root file can crowd out the more
specific files nearer your work. That second point is this playbook's reading of the documented
order, not a vendor statement; check what loaded (see below) rather than assuming.

The [AGENTS.md snippet](../templates/agents-md-snippet.md) is a starting point. Put the command
that runs your checks first: it lets Codex close the loop on its own work. For work that repeats,
the vendor suggests a [skill](https://learn.chatgpt.com/docs/build-skills) rather than a longer
`AGENTS.md`.

### Keep standing instructions current

Instructions accumulate. Global and nested `AGENTS.md` files, skills, custom agent definitions,
rules and hooks collect cautions and habits from past work, and the model follows them, including
the ones whose reason has gone. Before a model change, and from time to time anyway, read
everything that loads into every session:

| Look in | For |
| --- | --- |
| `AGENTS.md` and `AGENTS.override.md` files: global, project root, nested | Rules whose reason no longer holds; "never" where "ask first" was meant; an ownership sentence ("you own this codebase"), which belongs in one task's prompt only; an override higher in the tree that masks the file you edited |
| Skills: `.agents/skills` from the current directory up to the repository root, and `~/.agents/skills` | Skills you did not install on purpose, and instructions to delegate. Codex follows `AGENTS.md` or skill instructions that request subagents |
| Custom agents in `.codex/agents/` and `~/.codex/agents/` | Model, effort and instructions you no longer intend |
| Codex memories | Remembered context from earlier work that no longer holds; `/memories` controls them per chat |
| `config.toml`, profiles, rules and hooks | Defaults for model, sandbox and approvals that differ from what your run cards say |
| Prompts carried over from an older model | Requests to write out reasoning, instructions to think less, budgets shown to the model |

Two checks help: ask Codex in a fresh session which instruction files are active (the
AGENTS.md page suggests exactly this, from the repository root and from a subdirectory), and run
`/debug-config` to see which configuration layers are in force.

A configuration check describes the moment it ran. Other tools, updates and teammates can change
your Codex configuration, skills or trust settings afterwards. Re-check before a run that relies
on them.

For each finding, note the file and line, what is wrong, and the exact replacement. Rewrite
absolute rules with their scope and reason instead of deleting a safeguard you still need, and
make the change as its own reviewed task. A third-party skill or plugin is optional: it can shape
how a task is done, but it never adds permissions or overrides the task's boundaries.

## Anti-patterns

| Anti-pattern | Why it fails | Fix |
| --- | --- | --- |
| "Be thorough" or "be careful" in place of criteria | It does not say what done looks like or how to check it | State the proof |
| Durable rules repeated in every prompt | The vendor lists this as a common mistake; the rules drift between prompts | Move them to `AGENTS.md` or a skill |
| Scope by omission | Silence is read as permission | List what may change |
| Proof left to the end, or left out | The task gets defined by whatever was built | Write `<proof>` second |
| One chat for an entire project | Context bloats; the vendor recommends one chat per coherent unit of work | Split into work items |
| One prompt for two unrelated tasks | Neither gets a clear done condition | Split into two work items |
