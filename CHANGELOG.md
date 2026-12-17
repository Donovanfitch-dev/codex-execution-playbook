# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html): a major version changes the meaning
of a template field or a tier, a minor version adds guidance or templates, and a patch version
corrects text or refreshes the model data.

## [Unreleased]

### Added

- Mission-level workflow compression: accountable direct lead, upfront conditional authorization,
  evidence checkpoints distinct from owner decisions, candidate-bound independent verification,
  bounded correction, continuity and measurable owner involvement.

## [1.0.2] - 2026-12-14

Model data refresh for GPT-6.3 Astra. No template field, tier or piece of guidance changes
meaning.

### Changed

- Model data re-verified against every linked OpenAI page on 2026-12-14. The Advanced tier now
  maps to GPT-6.3 Astra (`gpt-6.3-astra`), released on December 11, 2026; GPT-6.2 Astra is listed
  as an earlier model. The model-selection quotes, the starting effort for GPT-6.3 Astra, the
  effort labels by plan and the Fast mode models are updated.
- Model data adds Persistent mode for GPT-6.3 Astra: off by default, effort fixed while active,
  can rest and resume on its own, and can use substantially more tokens. On supported models
  `/goal` turns it on. It also records that Codex CLI 0.177.3 made GPT-6.3 Astra the default
  model of the bundled catalog, so a session that does not name a model can change model with a
  client update.
- Examples 3 to 6 name GPT-6.3 Astra as the Advanced tier model, and example 6 uses
  `codex exec --model gpt-6.3-astra`.

### Fixed

- Model data: the maximum context set with `model_context_window` is 872,000 tokens for
  GPT-6.3 Astra and GPT-6.2 Sol, not 1 million.
- Model data: a usage example the vendor's models page no longer carries is replaced with one
  from the pricing page.

## [1.0.1] - 2026-12-01

Maintenance. Corrections to the checker, the documentation and the single-file edition; no
template field, tier or piece of guidance changes meaning.

### Fixed

- Checker: only the generated release output in `dist/release/` is skipped. A directory named
  `release` anywhere else is checked like the rest of the repository.
- Checker: the distributed copies are checked themselves, not only their sources. The single-file
  edition and the skill's templates must keep every prompt with an authority block, every safety
  clause and the fixed persistence text, so a build change that drops a clause fails.
  `python3 scripts/check.py --release DIR` checks built release assets the same way, and CI runs
  it on every push.
- Checker: a reviewed exception now covers one whole sentence and one rule. Words added to that
  sentence, the same words in another sentence, and every other rule are still checked.
- Checker: representative rewordings and gaps that the earlier rules missed are now detected:
  encouragement in place of a grant word, a statement that no approval is needed, other
  phrasings of a forced push and of using a credential found in the environment, an instruction
  to set the stop conditions aside, a pause trigger that goes on to grant something, the words
  "every" and "prod" in permission fields, a run card and prompt that name different targets for
  the same step, a production release on the run card without a gate in the prompt, a block
  outside the prompt that asks for a step the run card does not grant, and prose that tells the
  reader to pass an enforcement-bypass flag. These remain static checks of wording: a determined
  rewording can still pass, and they do not prove a prompt safe.
- README: "every fenced block" excludes mermaid diagrams, and only `dist/release/` is left out
  of the text-file checks.
- Single-file edition: the preamble now carries the attribution line, with the author, the source
  and the CC BY 4.0 license URL, so a standalone copy carries them.

### Tests

- 17 new weakening fixtures and 2 new legitimate-change fixtures (43 weakenings that must fail
  and 9 legitimate changes that must pass in all), a release-asset test, and unit tests for
  exceptions, cancelled restrictions and the release-output exclusion.

## [1.0.0] - 2026-12-01

First public edition.

### Added

- Framework reference in nine chapters: overview with eight common tasks, model selection,
  topology, strategy and packaging, prompt construction, authority and safety (including the
  sandbox and approval policy as enforcement), workspace isolation and sessions, verification,
  fallback and escalation, completion and release.
- One-page quick reference.
- Model and platform data snapshot, verified against OpenAI's Codex documentation on
  2026-11-30, with the sandbox, approval and non-interactive pages re-read on 2026-12-01: tier mapping for GPT-6 Luna, GPT-6.2 Sol and GPT-6.2 Astra, reasoning effort levels
  and labels, speed modes, and the Codex settings and commands the chapters rely on.
- Nine templates: run card, execution prompt, quick prompt, gated change, subagent brief, review
  brief, handoff note, completion report, AGENTS.md snippet.
- Seven worked examples on fictional repositories: routine coding task, bounded feature
  implementation, complex debugging, architectural reconciliation, security-sensitive change,
  independent verification, session continuation.
- `execution-brief` skill for Codex.
- Single-file edition generated from the modular documents.
- Build script, consistency checker, unit tests, regression fixtures and CI. The checker treats
  every fenced block as a prompt (complete authority blocks with their fixed sentences,
  pause-only additions to `<stop_and_ask>`, a closed Git and release field that matches the run
  card), rejects prose that permits a prohibited action, and rejects credential formats,
  encoded credentials, private paths and model names in any letter case in every text file.
  Release assets are built from the committed tree with `git archive` and record their source
  commit.
- Licensing map in `LICENSE` and `LICENSE-TEMPLATES`, and a license notice that travels with the
  skill folder and skill archive.
