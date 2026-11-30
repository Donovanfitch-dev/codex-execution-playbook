# Workspace and Git isolation

Most damage from an agent session is not a bad line of code. It is a good change made in the
wrong place: the wrong repository, a stale branch, or a checkout another session was already
using. This chapter is about making the place unambiguous, and about the sessions that work in
it.

## One writer per checkout

Two sessions writing to the same checkout each see the other's half-finished edits as the state
of the code. Tests fail for reasons neither caused, and each "fixes" the other's work. The rule
that prevents it is simple: at any moment, a checkout has one writer. The vendor's
[best practices](https://learn.chatgpt.com/guides/best-practices) guide lists "running live tasks
on the same files without using Git worktrees" among the common mistakes.

## Where Codex runs

The vendor's [environments](https://learn.chatgpt.com/docs/environments/modes) page describes
three places a Codex chat can run.

| Environment | What it is | Use it when | Watch for |
| --- | --- | --- | --- |
| **Local** | Your current project directory | You are working alongside the session, or the change is small | It shares the checkout with you; keep your own edits out of its way |
| **Worktree** | A Git worktree created from your local checkout, on your machine | The session works in parallel with you, or several sessions work at once | The app starts it in a detached HEAD by default; a branch can be checked out in only one place at a time |
| **Cloud** | A remote task with its own workspace in a cloud environment | Work should run remotely, keep going while your computer sleeps, or several tasks need the same prepared setup | Your local files, running processes, sign-ins and VPN access are not transferred; the environment holds its own copy of the repository and the secrets you configure |

Local and Worktree chats run on your computer. Choosing Cloud is a decision about where your
repository and its secrets live while the task runs, so treat it like any other transfer of
repository content: decide it per repository, before the task, and write it on the run card.

## Worktrees

### In the desktop app

The vendor's [worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) page
describes selecting **Worktree** under the composer and choosing the branch to base it on; Codex
then creates the worktree and works in it. **Handoff** moves a chat and its changes between the
worktree and your local checkout, handling the Git operations. To keep the work on the worktree,
turn it into a branch with **Create branch here**.

A worktree is a fresh checkout. Dependencies and files that are not in Git are not there. The
desktop app's [local environments](https://learn.chatgpt.com/docs/environments/local-environment)
can run a setup script when a worktree is created. Do not copy credentials into a worktree that
its task does not need.

### With plain Git and the CLI

```bash
git worktree add ../project-feature-a -b feature-a    # new branch in a new directory
codex --cd ../project-feature-a                       # start the session there

git worktree list                                     # see what exists
git worktree remove ../project-feature-a              # clean up when merged
```

The CLI can also create a managed worktree with `--worktree`, for example
`codex exec --worktree "..."`; see the vendor's
[CLI commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli) page for the
options it can and cannot be combined with.

### For delegated writers

Subagents inherit the parent's sandbox, and by default they work in the same checkout. Prefer
read-only subagents. If two agents must write, give each its own worktree, and let one thread
merge.

## Before the first edit

Four commands establish where a session is:

```bash
git rev-parse --show-toplevel     # which repository
git branch --show-current         # which branch
git status --short                # what is already modified
git worktree list                 # which checkouts exist
```

In a Codex session, `/status` also shows which directories are in the workspace, which can
include temporary directories as well as the project.

If `git status` shows modifications the task did not make, they belong to someone. Leave them
alone: no stash, no reset, no reformatting. Mention them in the report.

The vendor's security guidance adds one habit: keep `git status` clean before delegating to
Codex, so its changes are easy to isolate and revert.

## Keeping a session on one task

A session that drifts across tasks ends with a diff nobody can review. The vendor recommends one
chat per coherent unit of work. Two habits keep it there:

- **Side findings become notes.** When the session notices an unrelated problem, it lists it as a
  follow-up and carries on.
- **A change that spans repositories is several tasks.** See below.

### Work that spans repositories

A change that needs edits in two repositories, such as a service and its client library, is not
one task with a wider scope. Split it:

1. **Agree what the repositories must share** before anyone edits: the interface, the order of
   release, the compatibility window. A propose-mode task, or Plan mode, can draft this.
2. **Run one work item per repository**, each with its own session, checkout, run card, scope and
   checks. The session in one repository does not edit the other.
3. **Reconcile at the interface.** The proof for the second work item includes the contract agreed
   in step 1.

Planning may read several repositories. Implementation stays inside one.

## Sessions: continue, start fresh or hand over

A long conversation accumulates context that was true earlier and may not be now. Every run
starts in one of four ways, and the run card's `Session` line records which:

| Session | Codex | Use it when |
| --- | --- | --- |
| **Continuing** | Keep going in the same chat, or `/resume` and `codex resume` for a saved one | The next step is part of the same work item, in the same place |
| **Fresh** | A new chat (`/new`) | A new work item |
| **From a handoff note** | A new chat whose first message points at the note | The same work continues after planning, after a break, or when context is full at a natural boundary |
| **Independent review** | A new chat with only the review brief, or a separate non-interactive `codex exec` run | Someone other than the author checks the work |

Three Codex features look like a new session and are not one:

- **Fork** (`/fork`, `codex fork`) starts a new chat that preserves the original transcript. It is
  useful when work branches. It is not independent: the fork carries the author's reasoning.
- **Compaction** (`/compact`, and automatic compaction) summarizes earlier context to keep a long
  chat going. At a natural boundary, a written handoff and a fresh chat is usually cleaner than
  compacting again and again.
- **Changing directory** in the same chat changes where commands run, not what the session knows
  or what it is allowed to do.

A new chat also is not entirely blank if memories are on. The vendor's
[memories](https://learn.chatgpt.com/docs/customization/memories) page describes local Codex
memories that carry useful context from earlier work into later chats; in the CLI, `/memories`
controls whether the current chat can use them. For an independent review, or a fresh start that
must not lean on earlier conclusions, turn them off for that chat.

Start a new session when the old context would mislead more than it helps: a different place, a
different goal, a different role (the next step is a review), or a different contract (the scope,
the release steps or the source of truth changed).

Moving from planning to implementation is the most common boundary. Hand over with a written
[handoff note](../templates/handoff-note.md) instead of relying on conversation history. The note
has to stand on its own: goal, authority, decisions made, state of the workspace, what is
verified, what is next. Approvals given in the old conversation do not carry over; the next
session takes its authority from the note and from you. The same note works when work moves
between tools, for example from another coding agent to Codex.

## Leaving the workspace clean

A session ends cleanly when its final report answers three questions.

| Question | Evidence |
| --- | --- |
| What changed? | `git status` and `git diff`, with every changed file explained by the task |
| What proves it? | The checks that ran and their output; the checks that did not run |
| What is left behind? | Branches, worktrees, cloud tasks, uncommitted edits, background processes the session started, stale documentation, follow-up items |

The vendor's prompting guide for its current models (linked from
[model data](model-data.md#vendor-prompting-guidance)) adds a practical point when several agents
share a machine: have each one stop the background jobs it started and remove the temporary files
it created once they are no longer needed. Someone who never saw the conversation should be able
to pick the work up from the report and the repository alone.
