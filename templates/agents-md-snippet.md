# AGENTS.md snippet

**Use when:** you want the playbook's standing rules applied to every Codex session in a
repository, without repeating them in each prompt.

**How to fill it in:** replace each `{{placeholder}}`, delete what does not fit your project, and
paste the block into the repository's root `AGENTS.md`. Keep the file short: Codex combines the
global file and every `AGENTS.md` from the project root down to the working directory, up to a
size limit (32 KiB by default), so a long root file leaves less room for the specific ones. These
lines are guidance to the model; anything that must hold every time belongs in the sandbox,
approval settings, rules or CI (see
[authority and safety](../docs/04-authority-and-safety.md#prompts-are-not-enforcement)).

```text
## Working agreement

- Checks: run `{{command that runs tests, types and lint}}` before reporting a change as done,
  and show the output.
- Scope: change only what the task needs. Leave unrelated files and existing uncommitted work
  alone; list anything else worth fixing as a follow-up.
- Git and release: do not commit, push, open pull requests or release (merge, tag, publish,
  deploy) unless the task says so and names the target.
- Ask first before deleting files you did not create, rewriting history, installing or upgrading
  dependencies, or changing configuration outside this repository.
- Risky areas: for {{the parts of this project where a mistake is expensive or hard to undo}},
  write a short proposal (today and after, what breaks if wrong, rollback, proof) and wait for
  approval of the specific change.
- Keep going through ordinary errors and timeouts; pause and ask when the way forward is out of
  scope, a step cannot be undone, or access is missing. A denied action or a sandbox block stays
  denied; ask for that one step with a reason, or report it.
- Delegation: work in the main thread unless the task asks for subagents.
- Reports: outcome and status first (verified, unverified, partial, blocked, not started), then
  changes, each check with its result (passed, failed, blocked, not run), what was not verified,
  and the branch, commit and push state.
```

## Notes

- The first line is the most valuable one. If you keep only one, keep the check command.
- Do not put model names, effort levels or sandbox settings here. They are session settings, set
  in the tool or `config.toml`, and they change; see [model data](../docs/model-data.md).
- **Do not put an ownership sentence here.** "You own this codebase" changes how freely the model
  restructures code on every task. Use it only inside one task's prompt, with a named boundary;
  see [ownership](../docs/04-authority-and-safety.md#ownership-maintenance-or-architecture).
- **Mind delegation lines.** Codex follows `AGENTS.md` and skill instructions that ask for
  subagents. Add one only if you want delegation on every task this file covers.
- **Write "ask first before X", not "never X",** for actions you want to keep control of. Keep
  "never" for things that must not happen at all.
- Put task-specific detail in nested `AGENTS.md` files close to the code it concerns, and review
  every file when you change models. See
  [standing instructions](../docs/03-prompt-construction.md#keep-standing-instructions-current).
