# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html): a major version changes the meaning
of a template field or a tier, a minor version adds guidance or templates, and a patch version
corrects text or refreshes the model data.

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
