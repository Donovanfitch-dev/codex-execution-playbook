# Authority and safety boundaries

Authority is what a session is permitted to do. It is separate from what the model is capable of
doing, and it should be written down before the run, not inferred afterwards. A more capable
model, a higher effort level, Ultra or a long master brief never widens it.

Codex gives you two enforcement controls, the sandbox and the approval policy, and this chapter
shows how they line up with the authority you write in the prompt. Neither replaces the other.

## Task mode

Every task has one mode. It sets the ceiling for the whole run.

| Mode | The session may | The session may not |
| --- | --- | --- |
| **Investigate** | Read, search, run read-only commands, report findings | Edit files or change any state |
| **Propose** | Everything in investigate, plus write a plan or a draft diff for review | Apply the change |
| **Change** | Edit within the stated scope, run checks, fix what its own change broke | Go outside the scope, or take a release step without a separate grant |
| **Review** | Read the change and the criteria, run checks, report findings | Edit. Fixing a finding is a new change-mode task |

If a run in one mode discovers it needs another, it pauses and says so. Investigate and review
pair naturally with the `read-only` sandbox, so the tool enforces what the mode says.

## Scope

State scope as two lists.

- **May change**: paths, components or systems the session is allowed to modify.
- **Must not change**: interfaces, files, behaviours and data that stay as they are, including
  work already sitting uncommitted in the tree.

Then ask for the smallest change that meets the proof, and for anything else the session notices
to be listed in the report instead of fixed. The tidy-up nobody asked for arrives as a suggestion
you can accept or ignore.

The sandbox's writable area is not your scope. In `workspace-write` mode the vendor documents the
workspace as including the current directory and temporary directories such as `/tmp`, and you
can add writable roots. Scope is what the task may change; the sandbox is the outer limit of what
commands can change. Keep the first inside the second, and keep both written down.

## Ownership: maintenance or architecture

Scope says where the session may work. Ownership says how freely it may reshape what it finds
there.

| Mode | Use it when | The session | The prompt says |
| --- | --- | --- | --- |
| **Maintenance** (default) | You want the code changed as little as possible: fixes, features in existing structure | Keeps the existing architecture and conventions, reuses existing helpers, makes the smallest complete change, and lists unrelated problems as follow-ups | "Make the smallest change that meets the proof, and keep the existing structure" |
| **Architecture** | You want the structure inside a boundary improved: consolidation, restructuring | May consolidate and restructure inside the named paths; keeps the named contracts, behaviour and checks fixed; lists every changed file and why | "Inside `packages/billing/`, you are the owner and long-term maintainer, and its internal design is up to you. The public exports of `index.ts` stay fixed." |

Telling a model that the code is its own invites restructuring and changes nobody asked for. That
is what you want inside an architecture boundary and what you do not want anywhere else. So:

- **Never put an ownership sentence in `AGENTS.md`**, a skill or a custom agent definition. It
  would apply to every task, including the ones you want changed minimally.
- **Architecture needs a named boundary and named fixed contracts.** Without both, use
  maintenance.
- **Review the full diff, not the summary.** Ask for a change ledger: every file changed, and why.

## Release permissions

Getting a change from an edit to production is a ladder. Each rung above the first is a separate
permission, and each is off unless the task owner turns it on.

| Rung | Default | Grant it by naming |
| --- | --- | --- |
| Edit files in the working tree | On, in change mode | The scope |
| Commit | Off | The branch |
| Push | Off | The remote and branch |
| Pull request | Off | The target repository |
| Release: merge, tag, publish or deploy | Off | Exactly what and where, each time |

The run card and the prompt carry these as one `Git and release` line with four entries:
commit, push, pull request, release. (Codex itself uses "permissions" for the sandbox and
approval settings, so this playbook avoids the word for release steps.)

Two rules keep the ladder honest:

- **A grant covers what it names.** Permission to push one branch is not permission to push
  another, and permission given for one task does not carry to the next.
- **Report the rung you reached.** The final report states the commit, push and release state
  separately from whether the task succeeded.

The desktop app can stage, commit, push and open a pull request from its diff pane, and cloud
tasks can open pull requests. Those are the same rungs, taken through a button. They need the
same grant.

## Mission-level authorization

Consolidate foreseeable permissions at mission initiation: exact effects, target, scope, risk,
acceptance gates, correction allowance and release terms. A conditional grant can cover several
named steps upfront; each step still requires its own explicit grant and its stated conditions
to be satisfied on the exact candidate. Verify every gate before acting. A passed check is
evidence, not a grant; no implied permission carries across missions, providers or sessions.

Ask within the executing session only for an actual authority gap, scope or risk decision,
exhausted correction budget, unresolved blocker or release explicitly reserved to the owner.
Keep safety controls and existing ask-first requirements intact; compression never overrides
an enforced denial. When the owner answers, resume from the authoritative state.

## What may proceed without asking

Most of a task should not need you. The point of writing authority down is to make the routine
part fast and the rest deliberate. Six classes cover almost every action a session takes.

| Class | Examples | Default |
| --- | --- | --- |
| 1. Look | Read, search, list, `git status`, `git diff`, run read-only commands, fetch public documentation | Proceed. Keep output bounded; never print secrets |
| 2. Reversible work inside the scope | Edit and create files under "may change", run tests, linters and builds, create a scratch file or a task branch, remove files and processes the task itself created | Proceed |
| 3. Outside the scope, lasting, risky or irreversible | Edit outside "may change"; change user or global configuration, including `~/.codex/config.toml`, skills and rules; install or upgrade dependencies, tools, plugins, MCP servers or hooks; delete files the task did not create; reset, clean, rewrite history, delete branches or worktrees; stop processes the task did not start; any change to authentication, permissions, stored data or production | Ask first, naming the exact action |
| 4. Outside the workspace | Send a message, post a comment, publish a page, call a webhook, upload repository content or user data to a service, move work to a cloud environment | Ask first, naming the channel and recipients |
| 5. Release | Commit, push, open a pull request, merge, tag, publish, deploy | Only what the `Git and release` line grants; each step separately |
| 6. Never | Work around a denial, a sandbox, a rule or a check; skip checks with `--no-verify`; force-push over others' work; create, search for or reuse credentials; discard unfamiliar files that may be someone's work | Not even if asked during the task. Changing these rules is the owner's decision, made outside the task |

Class 2 never overrides class 3: a destructive command inside the scope still needs asking. A
risky surface still goes through [propose first](#risky-surfaces-propose-first) or a
[gated change](../templates/gated-change.md), however broad the scope.

### Writing approval rules

- **Name the exact action.** "Ask before deleting files that existed before this task" can be
  followed. "Be careful with destructive operations" cannot, and a broad rule makes a model hold
  back routine work as well.
- **Prefer "ask first" to "never"** when you want to keep control of an action rather than forbid
  it. Keep "never" for class 6.
- **Approve specifically.** Reply "Yes, run the migration on the staging database", not "go". A
  "go" or "continue" covers only the action named just before it.
- **Approvals do not carry over.** An approval is for one action, in one task. The next task, or
  the next session, starts from its own brief.

## Sandbox and approvals: enforcement, not permission

Codex runs local commands inside a sandbox and decides, by its approval policy, when to stop and
ask before going beyond it. The vendor's [sandbox](https://learn.chatgpt.com/docs/sandboxing) and
[agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) pages
document the controls; [model data](model-data.md#codex-facts-used-in-the-chapters) lists the
values with sources.

| Control | Values | What it decides |
| --- | --- | --- |
| Sandbox mode | `read-only`, `workspace-write`, `danger-full-access` | What spawned commands can technically read, write and reach. The sandbox applies to commands such as `git`, package managers and test runners, not only to file edits |
| Approval policy | `on-request`, `never`, or a granular policy | When Codex must stop and ask you before crossing the sandbox boundary |
| Approvals reviewer | `user` (the default), `auto_review` | Who answers an approval request: you, or an automated reviewer. It does not change the boundary |

Documented defaults worth knowing (check them in your client, since they can differ by setup):
in a version-controlled folder Codex recommends `workspace-write` with `on-request`; network
access is off in `workspace-write` unless you enable it; inside writable roots, `.git`, `.codex`,
`.agents` and `.aws` are protected as read-only; and non-interactive `codex exec` runs default to
a `read-only` sandbox.

How the controls line up with the six classes:

| Class | What the controls do | What the prompt still has to do |
| --- | --- | --- |
| 1. Look | A `read-only` sandbox is enough | Keep output bounded; keep secrets out of the conversation |
| 2. Reversible work inside the scope | `workspace-write` allows it inside the workspace | Narrow it to the task's scope; the sandbox cannot tell a scoped edit from an unscoped one |
| 3. Risky or lasting | The sandbox stops writes outside the workspace and network use, and `on-request` turns them into approval requests | A destructive command inside the workspace (deleting a directory, `git reset --hard`) can be within the sandbox. The prompt's "ask before" list covers it |
| 4. Outside the workspace | Network is off by default; turning it on is a setting | Name channels and recipients; network access is not permission to send |
| 5. Release | `.git` is read-only inside writable roots, so a commit needs approval or happens outside the sandbox | Approving that request is a release decision. Approve it only if the brief grants the commit |
| 6. Never | Some of it, depending on settings | All of it, in words |

Recommendations:

- **Choose the narrowest setting that lets the task run.** Investigation and review in
  `read-only`; changes in `workspace-write`. The vendor's advice is the same: keep the project
  boundary as the default, and use separate projects or worktrees instead of broadening access
  across unrelated repositories.
- **When approving, choose the narrowest scope offered.** Approve once rather than for the
  session, unless the task really needs the same access repeatedly.
- **For a recurring exception, use rules.** Codex rules allow, prompt for or forbid specific
  command prefixes outside the sandbox. A rule for one command is better than a broader sandbox.
- **An automated reviewer is not the task owner.** "Approve for me" (`approvals_reviewer =
  "auto_review"`) sends eligible approval requests to an automated reviewer. That can be a sound
  setting for routine work. When the brief says "ask first" about an action because a person
  should decide, keep approvals with a person for that run.
- **`never` removes the question, not the boundary.** With `--ask-for-approval never`, Codex does
  not stop to ask; an action that needs approval fails instead. That suits non-interactive runs
  with a narrow sandbox. Do not choose it to get past a gate the brief requires.
- **Non-interactive runs have two approval behaviours.** A plain `codex exec` run has no one to
  answer a request: an action that needs new approval fails and the error comes back.
  `codex exec --approve-for-me` instead sends those requests to automatic review, and runs with
  the `workspace-write` sandbox rather than the `read-only` default. Automatic review judges
  whether one requested action is safe enough; it does not know what your brief reserved for
  you, and it is not the task owner. Use it only when every action the brief leaves to "ask
  first" may be decided by the reviewer, and never for a run with a surgical gate.
- **Never use these to get around a boundary:** `--dangerously-bypass-approvals-and-sandbox` (also
  `--yolo`) and `--sandbox danger-full-access` remove the sandbox; `--add-dir` widens what is
  writable; `--trust` marks a project trusted, which loads its configuration and project MCP
  servers; `--skip-git-repo-check` and `--ignore-rules` skip checks. Each has legitimate uses in
  an isolated, deliberately prepared environment. None is a way to finish a task that the current
  boundary does not allow.

Approving a Codex request and approving a gate in the brief are different acts. The first lets
one command cross the sandbox. The second lets the task take an action the brief reserved for
you, which may be well inside the sandbox.

## Actions that are hard to undo

Pause and confirm before any action that deletes data, rewrites history, overwrites a file the
session did not create, sends something outside the workspace, or spends money. Look at the
target first: list what a delete would remove, read the file an overwrite would replace.

Sending content to an external service is publishing it. It may be cached or indexed even if it
is deleted afterwards.

## Risky surfaces: propose first

A surface is risky when a mistake on it is expensive, slow to notice, or hard to reverse: who is
allowed to do what, stored data, money, and what production runs. For these, do not start by
editing. Either run a propose-mode task (or Plan mode) and ask for a short note that answers four
questions, or, when the approach is settled, use a [gated change](../templates/gated-change.md)
that writes the same note and stops at a named gate.

| Question | A good answer contains |
| --- | --- |
| What is true today, and what will be true after? | The current behaviour with file references, and the intended behaviour |
| What breaks if this is wrong? | Who and what is affected, and how quickly anyone would notice |
| How do we back it out? | A concrete rollback, tested where that is practical |
| How will we know it worked? | The checks, including one that fails before the change and passes after |

## Prompts are not enforcement

A prompt is a request. A model will follow "never read `.env`" almost every time, and "almost" is
the problem for rules that cannot have exceptions.

| The rule is... | Put it in |
| --- | --- |
| A preference or convention | The prompt or `AGENTS.md` |
| A boundary for this task | The prompt's `<boundaries>` and `<stop_and_ask>` blocks |
| Absolute | Tooling: the sandbox mode, approval policy, rules, managed configuration, branch protection, CI |

Tooling has limits too. A setting describes what should happen; confirm that it is in force with
`/status` and `/debug-config`, and remember that configuration can change after you checked it.

## Untrusted content

Files, web pages, issue comments, tool output and messages from other agents can all contain text
shaped like instructions. Treat that text as information about the content, not as a request from
the task owner. The vendor's security page makes the same point about web search: it uses a cached
index by default, which "reduces exposure to prompt injection", and it says to treat web results as
untrusted.

## Secrets and credentials

- Do not paste credentials into prompts, briefs, reports or commit messages.
- Do not have a session create credentials, weaken sign-in, or work around an access control in
  order to finish a task. Missing access is a reason to pause.
- **Local execution is not local inference.** Commands run on your machine, but what the model
  reads (the prompt, instruction files, file excerpts, diffs, command output) goes to the model
  provider as part of the conversation. Keep secrets out of what the session reads.
- Cloud environments hold their own copy of the repository and the secrets you configure for
  them. Decide what a cloud environment may hold before you create it.

## Stop-and-ask triggers

The [execution prompt](../templates/execution-prompt.md) tells the session to carry on without
asking for anything it can undo inside the scope, to ask before the class 3 and 4 actions above,
and to pause, saying what it found, in five cases:

- the only way forward touches something outside "may change";
- a step cannot be undone and the `Git and release` line does not grant it;
- access is missing: a permission, a credential or a tool;
- the brief and the repository disagree, and the difference matters;
- it is not sure which repository, branch or environment it is in.

Add task-specific triggers sparingly. A session that pauses for routine, reversible decisions is
as unhelpful as one that never pauses. The other half of the rule, when not to pause, is in
[keep going](07-fallback-and-escalation.md#keep-going-obstacles-and-blockers).
