# Quick reference

One page. The chapters are authoritative; this is the condensed form.

## 1. Session settings (applied in the tool)

| Setting | Default | Move off the default when |
| --- | --- | --- |
| **Model** | The Everyday tier | **Down** to Light: narrow, repeated, well-defined task. **Up** to Advanced: sustained reasoning across unfamiliar code, security, architecture |
| **Effort** | The level your client selects, recorded explicitly | **Down** one level: the check is strong. **Up** one level: a specific, evidenced miss. Max only after a measured shortfall at `xhigh` |
| **Speed** | Standard | A person is waiting and the extra usage is worth it |
| **Environment** | A worktree or a feature branch on your machine | **Local** for small work alongside you; **Cloud** only where the repository may run remotely |
| **Sandbox and approvals** | `workspace-write`, `on-request`, reviewed by you | **`read-only`** for investigation and review. **`never`** only for non-interactive runs with a narrow sandbox. **Automatic review** (`auto_review`, or `codex exec --approve-for-me`) only where the reviewer may decide every ask-first action; not with a gate. Never `danger-full-access` to get past a boundary |

Tiers: **Light** for focused, high-volume tasks; **Everyday** for most coding work; **Advanced**
for the hardest end-to-end work. Current models for each tier are in [model data](model-data.md).
Ultra adds subagents: record it as topology, not just effort. Confirm availability with `/model`
and `/status` before writing a setting on the run card.

## 2. Run plan (on the card and in the prompt)

| Plan | Default | Move off the default when |
| --- | --- | --- |
| **Topology** | Single thread | **Subagents**: independent, read-heavy or fresh-eyes work, asked for explicitly. **Parallel tasks**: independent work items, each in its own worktree or cloud task |
| **Strategy: checkpoints** | None | **Approve the plan first** (Plan mode): the approach is open. **Evidence gates**: continue when the prior check passes; stop for a named owner decision |
| **Strategy: unit of work** | The whole task | **One item at a time**: the items are alike, independent, and each has its own check |
| **Packaging** | Master: one brief carries the task to the final report, whatever its size | **Surgical gate**: one named action that must wait for your specific approval |

Before delegating, the independence test:

1. Can each piece be specified without another piece's result?
2. Does each writer have its own files, and its own checkout?
3. Is there one owner for reconciling the results?

Any "no": keep it in one thread.

**Mission compression:** one accountable lead, one bounded authorization, one canonical record.
Evidence gates advance automatically within authority; owner decisions stop the run.
Independent verification, bounded correction and conditional publication remain distinct.

## 3. Boundaries (in the prompt)

| Boundary | Write down |
| --- | --- |
| **Scope** | What may change; what must not. Ownership: maintenance (default, smallest change) or architecture (named paths, fixed contracts) |
| **Authority** | Mode: investigate, propose, change or review. Git and release: commit, push, pull request, release, each off unless granted for a named target. Ask first before lasting, risky or outside-the-workspace actions, named exactly. Never work around a denial, a sandbox or a check |
| **Proof** | Done conditions that can be observed; the checks and the evidence to capture; the verification rung required |
| **Exit** | When to pause and ask; when to keep going; what to try on a miss and how many times; the shape of the final report |

Risky surfaces (who may do what, stored data, money, what production runs): propose first, or a
gated change with one named gate.

## 4. Eight common tasks

| Task | Start with | Sandbox | Plan | Template |
| --- | --- | --- | --- | --- |
| Routine coding | Everyday, `low` or `medium` | `workspace-write` | One thread | Quick prompt |
| Bounded implementation | Everyday, `medium` | `workspace-write` | One thread, master | Execution prompt |
| Complex debugging | Advanced, `high` | `read-only`, then `workspace-write` | Reproduce first | Execution prompt |
| Architectural change | Advanced, `high` | `workspace-write`, own worktree | Architecture ownership | Execution prompt |
| Security-sensitive change | Advanced, `high` | `workspace-write`, approvals by you | Surgical gate | Gated change |
| Cross-repository work | Per repository | One checkout per repository | One work item per repository | Execution prompt, per repository |
| Long-horizon engineering | By difficulty, not duration | `workspace-write`, own worktree | Master, handoff notes | Execution prompt, handoff note |
| Independent review | At least the author's tier, `high` | `read-only` | Fresh session | Review brief |

## 5. Verification rungs

| Rung | Evidence | Typical minimum for |
| --- | --- | --- |
| 1 | Build, types, lint | Documentation and formatting |
| 2 | Targeted tests, including one that failed before | Routine code changes and bug fixes |
| 3 | The real program run and observed | User-visible behaviour |
| 4 | Independent review by a fresh session | Risky surfaces |
| 5 | Human review | Anything released |

Each check gets one result: passed, failed, blocked or not run.

## 6. Keep going, and on a miss

During the run: work through ordinary obstacles (errors, timeouts, empty results); leave
deliberate blockers (sandbox denials, refused approvals, protected files, missing credentials)
and report them; retry a cause at most twice; do not end with an offer to continue while
authorized work remains.

After a miss: classify first: **brief**, **environment**, **scope** or **capability**. Only a
capability miss climbs the ladder: raise effort a level at a time, then move up a tier, then Max
after a measured shortfall, then go back to the owner. A retry never widens scope, sandbox or
release steps.

## 7. Final report

Outcome and status word first (verified, unverified, partial, blocked, not started). Then
changes, evidence with one result per check, not verified, differences from the brief, workspace
state, follow-ups. Write for someone who was not there.

## Templates

| Need | Template |
| --- | --- |
| Record the decisions | [Run card](../templates/run-card.md) |
| Consequential task | [Execution prompt](../templates/execution-prompt.md) |
| Routine task | [Quick prompt](../templates/quick-prompt.md) |
| Risky surface, approved at a named step | [Gated change](../templates/gated-change.md) |
| Delegate to subagents | [Subagent brief](../templates/subagent-brief.md) |
| Review | [Review brief](../templates/review-brief.md) |
| Hand over | [Handoff note](../templates/handoff-note.md) |
| Report | [Completion report](../templates/completion-report.md) |
| Standing rules | [AGENTS.md snippet](../templates/agents-md-snippet.md) |
