# Worked examples

Seven tasks, each with a filled-in run card, a prompt you could send, the criteria for accepting
the result, and the shape of a complete report. The repositories, file paths and teams are
fictional.

| Example | Shows | Templates used |
| --- | --- | --- |
| [1. Routine coding task](01-routine-coding-task.md) | The Everyday tier at low effort for known-path work, in the local checkout | Run card, quick prompt |
| [2. Bounded feature implementation](02-bounded-feature-implementation.md) | A master brief for a feature inside existing structure; a commit that arrives as an approval request | Run card, execution prompt |
| [3. Complex debugging across services](03-complex-debugging.md) | Investigate mode in a read-only sandbox, on the Advanced tier, with two read-only subagents | Run card, execution prompt, subagent brief |
| [4. Architectural reconciliation](04-architectural-reconciliation.md) | Architecture ownership inside a named boundary, with characterization tests first | Run card, execution prompt |
| [5. Security-sensitive change](05-security-sensitive-change.md) | One surgical gate on authentication code; the difference between a gate and a sandbox approval | Run card, gated change |
| [6. Independent verification](06-independent-verification.md) | A fresh, read-only, non-interactive review that does not share the author's context | Run card, review brief |
| [7. Session continuation](07-session-continuation.md) | One master brief over two sessions: persistence, a handoff note, a fresh chat instead of resume or fork | Run card, execution prompt, handoff note |

## Reading the examples

- **Model names are dated.** The run cards name the models that filled each tier when
  [model data](../docs/model-data.md) was last verified. Read the tier first; substitute what your
  environment offers.
- **The configurations are recommendations.** Each example ends with what would change the
  recommendation. None of them has been benchmarked, and the commands in the checks belong to
  fictional projects.
- **The prompts are complete.** Each can be sent as written; where one points at a file or pasted
  notes, the example says what they contain.
- **Nothing here was run.** The "Report shape" sections describe what a complete report would
  contain. They are not output from a real session.
