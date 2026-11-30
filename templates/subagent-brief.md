# Subagent brief

**Use when:** you want Codex to hand bounded, independent pieces of a task to subagents. Apply the
[independence test](../docs/02-topology-and-strategy.md#the-independence-test) first.

**How to fill it in:** replace each `{{placeholder}}` and paste the block into the main thread's
prompt. Codex delegates when you ask; this block asks precisely. The vendor's advice for a
subagent prompt is to say how to divide the work, whether to wait for all agents, and what
summary to return. Subagents inherit this session's sandbox and approval settings.

```text
<delegation>
Use subagents for this part of the task, and only for this part:
{{the part to delegate}}
Start {{count}} subagents, one per {{unit}}:
- Agent 1: {{one question to answer or one change to make}}
- Agent 2: {{one question to answer or one change to make}}
Each agent may: {{read only | edit only these paths, in its own worktree: ...}}
Each agent may not: commit, push, release, contact external services, install anything, start
further agents, or work around a denial. If something is denied or missing, it stops that part
and reports it.
What is already known, so they do not redo it: {{findings, and what has been ruled out}}
Wait for all agents before continuing.
Each agent returns exactly:
1. Answer: {{one paragraph | a list of items with file and line}}
2. Evidence: the commands it ran and the relevant output, per item.
3. Confidence: what it checked directly, and what it inferred.
4. Not done: anything it could not complete, and why.
Keep each summary under {{length}}, with no full file contents or logs.
Then compare the summaries with the evidence yourself before using them, and resolve any
disagreement by reading the source, not by majority.
</delegation>
```

## Notes

- **One purpose per agent.** A brief with two goals returns two half-answers.
- **Prefer read-only agents.** If two agents must edit, each needs its own worktree, and only the
  main thread merges. See [workspace isolation](../docs/05-workspace-isolation.md#for-delegated-writers).
- **Set the agents' model on purpose.** Collection and mechanical work rarely need the main
  thread's settings; a custom agent definition can set its own model.
- **Verify before acting.** Treat each summary as evidence to check, not as a result to paste into
  your own report.
- **The count is a budget.** If the run needs more agents, that is a change of plan for you to
  approve.
