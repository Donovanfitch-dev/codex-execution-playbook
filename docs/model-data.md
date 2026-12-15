# Model and platform data (volatile)

**Verified: 2026-12-14**, by reading every linked OpenAI page again on 2026-12-14. The
command-line observation near the end of this file is from 2026-12-01 and was not repeated.

This is the only file in the playbook that names model versions, model identifiers, and the
current values of product settings. Everything here is a snapshot of vendor documentation, not
policy, and it will go out of date. Before a decision depends on a fact below, check the source
page, and then check that your own environment actually offers what the page describes.

OpenAI's Codex documentation is indexed at
[developers.openai.com/codex/llms.txt](https://developers.openai.com/codex/llms.txt); on the
verification date the pages themselves were served from `learn.chatgpt.com`. The ChatGPT model
picker, the OpenAI API, the Codex CLI and Codex cloud tasks are different surfaces, and a model or
setting available on one is not necessarily available on another.

## Tier mapping

The chapters use three tier names. On the verification date they map to the current lineup like
this. The "vendor description" column quotes OpenAI's [models](https://learn.chatgpt.com/docs/models)
page.

| Tier | Model | Codex model ID | Vendor description |
| --- | --- | --- | --- |
| Light | GPT-6 Luna | `gpt-6-luna` | "Our most efficient model for focused, high-volume tasks, including summarization, extraction, and focused coding." |
| Everyday | GPT-6.2 Sol | `gpt-6.2-sol` | "Use GPT-6.2 Sol for everyday tasks like editing code, drafting a report, or turning project notes into a plan." |
| Advanced | GPT-6.3 Astra | `gpt-6.3-astra` | "Choose Astra for tasks that need sustained reasoning across code, apps, or research." |

The tier names and the mapping are this playbook's. OpenAI does not use them.

The vendor's [model selection](https://learn.chatgpt.com/docs/model-selection) guide gives its
starting point as separate recommendations: "For most tasks in ChatGPT or Codex, start with
**GPT-6.2 Sol**", and "If **GPT-6.3 Astra** appears in your model picker, try it for complex
projects". It recommends GPT-6 Luna for small, repeatable tasks and GPT-6.1 Terra "when the task
requires visual reasoning, such as navigating browser or desktop apps". Terra is not part of the
tier mapping. Earlier models, including GPT-6.2 Astra (the Advanced model in earlier versions of
this playbook), GPT-6.1 Sol and GPT-6 Astra, are also listed on the models page.

GPT-6.3 Astra launched in ChatGPT, Codex and the API on December 11, 2026
([what's new](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)). While it
rolls out, the [pricing](https://learn.chatgpt.com/docs/pricing#feature-availability) page says to
check the model picker, or `/model` in the CLI, to see which models you can use.
GPT-6.2 Astra and GPT-6.2 Sol
launched on November 17, 2026
([what's new](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol)). In the CLI, choose a
model with `/model`, or start with `codex -m gpt-6.3-astra` or `codex --model gpt-6.2-sol`.

Codex CLI 0.177.3 (December 11, 2026) made GPT-6.3 Astra "the default model in the bundled
catalog" ([changelog](https://learn.chatgpt.com/docs/changelog)). If you do not specify a model,
the app, the CLI and the IDE extension use a recommended model
([models](https://learn.chatgpt.com/docs/models)), so the model a session runs on can change with
a client update unless `config.toml` or the command line names it.

### Context

From the [models](https://learn.chatgpt.com/docs/models) page:

| Model | Default context in Codex | Maximum |
| --- | --- | --- |
| GPT-6.3 Astra | 272,000 tokens | Up to 872,000 tokens, by setting `model_context_window` in `config.toml` |
| GPT-6.2 Sol | 500,000 tokens | Up to 872,000 tokens, by setting `model_context_window` in `config.toml` |

## Reasoning effort

Sources: [models](https://learn.chatgpt.com/docs/models),
[configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).

| Config value | Label in the app and IDE extension | Label in the CLI |
| --- | --- | --- |
| `low` | Light | Low |
| `medium` | Medium | Medium |
| `high` | High | High |
| `xhigh` | Extra High | Extra High |
| `max` | Max | Max |
| `ultra` | Ultra | Ultra |

The configuration reference describes `model_reasoning_effort` as the "reasoning effort
advertised by the selected model, such as `low`, `medium`, `high`, `xhigh`, `max`, or `ultra`.
Available levels depend on the model and client." The models page adds:

- For GPT-6.3 Astra, "try **Light** (`low` in configuration) for a quick first pass". For
  GPT-6.2 Sol, "start with the effort your client selects and adjust it". For Luna, start with
  High. For GPT-6 Astra, start with Light (`low`).
- The levels shown depend on the plan: the page's example shows **Light**, **Medium** and **Pro**
  for GPT-6.3 Astra on a Pro account, and **Light** and **Medium** on Plus. The page does not
  give a configuration value for the **Pro** label.
- **Max** "gives the selected model more time to reason about a single task".
- **Ultra** "uses subagents to handle separate parts of a complex task in parallel". GPT-6 Luna
  supports levels up to Max, but not Ultra.
- "Most tasks do not need Max or Ultra." In the CLI, `/model`, then **More reasoning...**, shows
  a model's Max and Ultra options. In the desktop app, Ultra may first need turning on in
  **Settings** > **Configuration**.

### Persistent mode

Sources: [long-running work](https://learn.chatgpt.com/docs/long-running-work),
[what's new](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra).

- GPT-6.3 Astra offers **Persistent mode**, in which Codex "can continue iterating without
  waiting for another prompt".
- It is off by default. In the ChatGPT desktop app, **Settings** > **General** turns it on, which
  adds an infinity button next to the reasoning slider. Reasoning effort is fixed while it is
  active.
- It can keep a task open while it waits: when the app shows **Resting**, Codex is waiting
  between checks, and it "resumes on its own".
- "Persistent mode can use substantially more tokens on some tasks."
- On supported models, `/persistent` and `/goal` both turn on Persistent mode. On other models,
  `/goal` starts Goal mode.

## Speed

Source: [Fast and Ultrafast modes](https://learn.chatgpt.com/docs/agent-configuration/speed).

- **Fast** and **Ultrafast** generate tokens faster than **Standard** on the same model, and both
  can use more of your plan's allowance or credits.
- Fast supports GPT-6.3 Astra, GPT-6.2 Astra and GPT-6.2 Sol, and several earlier models
  ([pricing](https://learn.chatgpt.com/docs/pricing)). With ChatGPT sign-in, Fast is also
  available in the Codex CLI and the IDE extension.
- Ultrafast, on GPT-6.2 Astra and GPT-6.2 Sol, generates tokens at up to 4.5 times the speed of
  Standard. Which models a plan can use with Ultrafast depends on the plan. The pricing page
  lists no Ultrafast rate for GPT-6.3 Astra.
- In `config.toml`, `service_tier = "fast"` selects Fast for new turns
  ([configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)).

## Vendor prompting guidance

Source: [Prompting GPT-6.2 in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra),
which the page says applies across the GPT-6.2 model family. On the verification date there was
no equivalent page for GPT-6.3 Astra. The chapters use these points:

| Point | Where the playbook uses it |
| --- | --- |
| Describe what you need as you would to a colleague who knows the project, then say what you will look for when you review the work | [Prompt construction](03-prompt-construction.md#what-the-vendor-recommends) |
| Higher reasoning effort can help a model stay with a long task through the final checks; say what counts as finished. Medium for a quick survey, High for tracing one suspected cause across systems, Extra High when several causes may interact | [What effort does not do](01-model-selection.md#what-effort-does-not-do), [example 3](../examples/03-complex-debugging.md) |
| "Use subagents as needed" gives Codex permission to decide when to delegate; with Ultra it decides on its own | [Subagents](02-topology-and-strategy.md#subagents) |
| Keep `AGENTS.md` lean: requirements and conventions Codex cannot infer | [Standing instructions](03-prompt-construction.md#standing-instructions-agentsmd) |
| When several agents share a machine, each should stop the background jobs it started and remove the temporary files it created | [Leaving the workspace clean](05-workspace-isolation.md#leaving-the-workspace-clean) |

## Usage and pricing

Codex usage with ChatGPT sign-in draws on a plan's allowance or ChatGPT credits, at rates that
depend on the model and the speed; on the pricing page, for example, GPT-6.3 Astra's per-token
rates at Standard speed are higher than GPT-6.2 Sol's. This playbook does not reproduce
the rates. See the vendor's [pricing](https://learn.chatgpt.com/docs/pricing) page, and the OpenAI API
pricing for API key use.

## Codex facts used in the chapters

| Fact | Source |
| --- | --- |
| Sandbox modes are `read-only`, `workspace-write` and `danger-full-access`; the sandbox applies to spawned commands, not only to file edits | [Sandbox](https://learn.chatgpt.com/docs/sandboxing) |
| Approval policies are `on-request`, `never`, and a granular policy; `untrusted` is no longer a selectable approval policy | [Sandbox](https://learn.chatgpt.com/docs/sandboxing), [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) |
| The configuration reference's description of `approval_policy` says "`on-failure` is deprecated" and recommends `on-request` for interactive runs and `never` for non-interactive runs | [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) |
| `approvals_reviewer` is `user` by default; `auto_review` sends eligible approval requests to an automated reviewer ("Approve for me") and does not change the sandbox boundary | [Sandbox](https://learn.chatgpt.com/docs/sandboxing), [permission modes](https://learn.chatgpt.com/docs/permission-modes) |
| In a version-controlled folder Codex recommends `workspace-write` with `on-request`; in other folders, `read-only`; it may start read-only until you trust the directory | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| Network access is off by default in `workspace-write` | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| The workspace includes the current directory and temporary directories such as `/tmp`; `/status` shows which directories are in it; `sandbox_workspace_write.exclude_slash_tmp` and `exclude_tmpdir_env_var` remove the temporary directories | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security), [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) |
| Inside writable roots, `.git`, `.agents`, `.codex` and `.aws` are protected as read-only | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| `--dangerously-bypass-approvals-and-sandbox` (alias `--yolo`) runs with no sandbox and no approvals | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| Rules allow, prompt for or forbid command prefixes outside the sandbox | [Sandbox](https://learn.chatgpt.com/docs/sandboxing), [rules](https://learn.chatgpt.com/docs/agent-configuration/rules) |
| `codex exec` runs in a `read-only` sandbox by default and requires a Git repository unless `--skip-git-repo-check` is passed; `--trust` loads a project's configuration and project MCP servers, which can run commands outside the sandbox | [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode) |
| `codex exec --approve-for-me` routes approval requests "through automatic review with the workspace-write sandbox"; `--full-auto` is no longer supported | [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode) |
| Automatic review applies only when approvals are interactive (`on-request` or a granular policy); with `never` there is nothing to review. It evaluates only actions that already need approval, does not change the sandbox boundary, and on a denial tells the agent not to pursue the same outcome by a workaround | [Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review), [agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| In non-interactive flows, or whenever a run cannot surface a fresh approval, an action that needs new approval fails and the error is returned | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| `AGENTS.md` discovery: a global file, then one file per directory from the project root to the current directory, concatenated root first, up to `project_doc_max_bytes` (32 KiB by default) | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |
| Skills load from `.agents/skills` in each directory from the current one up to the repository root, from `~/.agents/skills`, and from system locations; a skill is a folder with a `SKILL.md` that has `name` and `description` front matter | [Build skills](https://learn.chatgpt.com/docs/build-skills) |
| Current releases enable subagent workflows by default; local Codex delegates when asked or when `AGENTS.md` or skill instructions request it; Ultra delegates proactively; subagents inherit the sandbox and approval settings | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| `agents.enabled` enables or disables the multi-agent tools (default `true`); custom agents live in `.codex/agents/` or `~/.codex/agents/` | [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference), [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| `/review` starts a dedicated reviewer that reads the selected diff and reports findings without changing the working tree | [Code review](https://learn.chatgpt.com/docs/code-review) |
| `/plan` toggles Plan mode; `/goal` starts Goal mode, where the goal text becomes the first prompt and the completion criteria. On models that support Persistent mode, `/goal` turns on Persistent mode instead (see [Persistent mode](#persistent-mode)) | [Best practices](https://learn.chatgpt.com/guides/best-practices), [long-running work](https://learn.chatgpt.com/docs/long-running-work) |
| `/resume` and `codex resume` continue a saved chat; `/fork` and `codex fork` start a new chat that preserves the original transcript; `/compact` summarizes earlier context, and Codex also compacts automatically | [Best practices](https://learn.chatgpt.com/guides/best-practices), [CLI commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli) |
| Local Codex memories can carry context from earlier work into later chats; `/memories` controls whether the current chat uses them or contributes to them | [Memories](https://learn.chatgpt.com/docs/customization/memories) |
| `/debug-config` prints the configuration layers and requirements in force | [CLI commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli) |
| App worktrees start in a detached HEAD by default; Handoff moves a chat between Local and Worktree; a branch can be checked out in only one place at a time | [Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) |
| A cloud task has its own working files; local files, running processes, browser sign-ins and VPN access are not transferred to it | [Codex environments](https://learn.chatgpt.com/docs/environments/modes) |
| On some models, safety monitoring can pause a task; on the CLI and mobile the task ends instead of offering a resume | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| Web search uses a cached index by default, which reduces exposure to prompt injection; results are to be treated as untrusted | [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) |
| Features carry maturity labels: under development, experimental, beta, stable, deprecated | [Feature maturity](https://learn.chatgpt.com/docs/feature-maturity) |

Observed in the author's environment with `codex-cli 0.169.0` (re-checked 2026-12-01):
`codex --help` listed the sandbox values `read-only`, `workspace-write` and `danger-full-access`,
the approval values `on-request` and `never` for `--ask-for-approval`, and the flags
`--approve-for-me` and `--dangerously-bypass-approvals-and-sandbox`. `codex exec --help` listed
`--sandbox`, `--approve-for-me` ("Route approval requests through automatic review using the
workspace-write sandbox") and `--dangerously-bypass-approvals-and-sandbox`, but not
`--ask-for-approval`. That is one client version on one machine; the pages above are the
reference.

## Re-verifying this file

1. Open each source page above and compare it with the tables.
2. In your own environment, confirm the model, effort and settings you plan to use, with the
   commands in the [model selection guide](01-model-selection.md#verify-before-you-depend-on-it).
3. Update the tables, the tier mapping and the **Verified** date at the top together.
4. Run `python3 scripts/check.py`. It fails if a versioned model name or a price appears in any
   stable chapter or template, and warns when the verified date is more than 90 days old.
