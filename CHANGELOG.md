# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Added

- Added [`cli-ergonomics-reviewer`](.claude/agents/client/cli-ergonomics-reviewer.md)
  to `.claude/agents/client/`: a Facta-Dev customization of the ei2
  [`specialist-engineering`](https://facta.dev/products/ei2) methodology (MIT)
  that audits a command's human-facing ergonomics — the `<module> <resource>
  <verb>` grammar, prompts under pipes, help and discoverability, TTY
  fallbacks and the terminal lifecycle guard — against `PLAYBOOK_CLI.md` §2,
  §4 and §5 as Satisfied/Violated/Not-Applicable findings with quoted
  evidence, a fabrication guardrail on ergonomics claims, the smallest fix per
  finding and a BLOCK | PASS verdict; provenance recorded in
  `.claude/agents/client/CREDITS.md`.

### Changed

- Recorded the twenty-one-companion registry sweep: the cross-repo
  relationship rule (`.claude/rules/playbooks.md`) and the README now read
  twenty-one implementations of the single playbook set, and
  [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension)
  and [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile)
  joined the sibling roster.
- Established the changelog convention: every change to this repository ships a dated entry here in the same change; README.md carries the synthesis and link.

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for cross-platform CLIs and TUIs.** `cli-best-practices`
  steers new code toward a headless core with TUI, print, JSON and
  stream-JSON frontends; stdout as data and stderr as diagnostics; a stable
  exit-code contract; TTY-aware behavior; the terminal lifecycle guard;
  untrusted-text sanitization; and the unbreakable layer contract.
  `cli-review` reviews a command, parser, output path, TUI, or diff and ranks
  architecture and stream/exit contracts first. `cli-port` ports shell
  scripts, legacy CLIs, or a web flow to a structured TypeScript CLI.
- **A drop-in ESLint config.** `lints/eslint.config.mjs` (ESLint 9 flat
  config + typescript-eslint 8, strictTypeChecked) turns the layer contract
  into red-on-save output: `no-restricted-imports` keeps the core off the TUI
  and commands and the commands off the TUI; `no-restricted-globals` keeps
  `process` out of the core; `no-eval`/`no-new-func` enforce the
  no-remote-code rule; `no-console` keeps stdout behind the output port.
- **Proof that every rule fires.** `lints/check/` holds one deliberate
  violation per rule plus a clean file, and `scripts/check-lints.sh` runs
  eslint and tsc over both, bounded and with stderr surfaced.
- **A skill validator, an example compiler, and a test suite.**
  `scripts/check-skill.py` checks frontmatter, links, eval cases and the
  plugin manifests; `scripts/check-examples.py` compiles every `ts` block;
  `tests/` covers the unit, contract, integration and CI-gate layers.
- **A worked review.** `examples/review-cli.md` shows the report shape and the
  architecture-first ranking on a small `deploy` command.

[Unreleased]: https://github.com/Facta-Dev/beautiful-cli/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-cli/compare/v0.1.1...v0.1.2
