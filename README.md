<p align="center">
  <img src="assets/icon.png" alt="Beautiful CLI: a terminal prompt on a dark field" width="160">
</p>

# Beautiful CLI

Three standard [Agent Skills](https://agentskills.io) and a lints config that
teach coding agents to write, review, port, and enforce idiomatic
**cross-platform command-line tools and terminal UIs** on TypeScript + Node:

- **`cli-best-practices`** loads whenever an agent writes or changes a CLI,
  and steers it toward a headless core, a stable exit-code contract and a
  safe terminal.
- **`cli-review`** reviews existing code (a command, parser, output path,
  TUI, or diff) and writes a prioritized report where every finding cites the
  rule it breaks and shows the fix.
- **`cli-port`** ports shell scripts, Click/Typer/cobra/commander CLIs, or a
  web flow to a structured TypeScript CLI with the same behavior, porting the
  original tests first.
- **`lints/`** is a drop-in ESLint 9 flat config whose layer walls and
  no-remote-code rules run in CI.

They work with Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Gemini CLI,
and any other agent that reads the Agent Skills format.

### Changelog

Every change to this repository is recorded in [CHANGELOG.md](CHANGELOG.md) — Keep a Changelog format, dated entries, newest first (see CLAUDE.md for the convention). Latest, in one line: the registry sweep reads the series as twenty-one implementations, adding beautiful-devops-cli, beautiful-devops-extension and beautiful-devops-mobile to the sibling roster, and the reviewer kit gains `cli-ergonomics-reviewer` — a Facta-Dev customization of the ei2 `specialist-engineering` methodology that audits a command's human-facing ergonomics.

## The playbooks

These skills are the runnable, machine-checked enforcement of the
[facta playbooks](https://github.com/Facta-Dev/ai-coding-playbook). Start with
[`PLAYBOOK_MASTER.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER.md) (the catalog, precedence and
cross-playbook invariants), then read
[`PLAYBOOK_CLI.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_CLI.md) for this stack, and use this repository as
the worked example. The set has the master plus the platform playbooks indexed in the playbook set's README §3,
split into `_PART<n>` files where needed; the repository also ships thirteen
runnable kits (Go, Rust, Node.js, Python, Java, extension, desktop, desktop-electron, React
Native, Android, iOS, frontend, CLI), the model-routing guide and the
instruction-budget tooling. The shared contracts (`PLAYBOOK_URLS.md`,
`PLAYBOOK_TESTS.md`, `PLAYBOOK_SECURITY.md`, `PLAYBOOK_AUDIT.md`,
`PLAYBOOK_CLAUDE_CODE.md`) apply across the series.

This repository is one of the twenty-one implementations of the single playbook
set (the **1:n** series: `ai-coding-playbook` is the 1, the Beautiful
repositories are the n). It implements `PLAYBOOK_CLI.md`; the playbook governs this
repository, and implementation gaps are reported upstream. The rule is in
[`PLAYBOOK_MASTER_PART3.md` §12](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER_PART3.md).

Before this repository's build, review or port skills run, a system or change is designed under [`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md): the user-scope `blueprint` skill interviews, locks the stack, and hands off a self-contained bundle naming this repository as the implementation.


## Why

A CLI is a public API that happens to have a terminal attached. The failures
are contracts, not syntax:

- A progress bar on stdout corrupts every pipe that consumes the command.
- An exit code changes from 1 to 2, and a CI script silently stops failing.
- A prompt in a non-TTY hangs a pipeline.
- A crashed TUI leaves the terminal in raw mode.
- A token is printed in `--debug`.
- A `curl | jq` happy path bypasses the SDK's retries, auth and error
  envelope.

Beautiful CLI is the contract that catches those before review.

## Agent kit (Claude Code)

This repo carries the `cli` kit plane from
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):
`.claude/agents`, `.claude/skills`, `.claude/commands`, and the
`model-routing:ollama` block in `CLAUDE.md`. Some agents in this pack are
Facta-Dev customizations of ei2 methodology agents
(https://facta.dev/products/ei2), used under their MIT license; the provenance
per agent is recorded in `.claude/agents/*/CREDITS.md`.

Verify or repair the wiring from the playbook checkout:

```
bash ai-coding-playbook/scripts/claude-kit/configure-repo.sh . --kit=cli --check
```

`configure-repo.sh` is idempotent, never deletes, and backs up
`.claude/settings.json` under `.claude/backups/` before any merge.

## Toolchain

The repository is built and maintained with the same code-intelligence and
token stack as the Beautiful series, installed and wired by
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):

| Tool | Role in this repository |
| --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | Generates the repository diagrams in `docs/architecture/` as explorable HTML, typed JSON and SVG exports. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Builds the queryable knowledge graph at `graphify-out/graph.json`; `/graphify` and `graphify query` answer cross-file questions. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Indexes symbols into `.codegraph/`; `codegraph explore`, `impact` and `affected` answer structural questions before grep. |
| [RTK](https://github.com/rtk-ai/rtk) | Token-optimized shell proxy: a `PreToolUse` hook rewrites commands and `rtk gain` reports the savings. |
| [Open Code Review](https://github.com/Facta-Dev/open-code-review) | Runs the deterministic review pre-pass: `ocr delegate` selects the reviewable files and rules, and `ocr review` adds line-level findings with a per-run model tier. |
| [claudectx](https://github.com/Horilla/claudectx) | Audits what the context loads and what it costs; `npx claudectx analyze` is read-only. |
| [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) | Optional second code graph over MCP, with the startup timeouts its large binary needs. |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | Codebase-comprehension plugin: layers, guided tours and the knowledge-graph dashboard. |
| [claude-code-cli-cost-tracker](https://github.com/Facta-Dev/claude-code-cli-cost-tracker) | Stop-hook accounting: per-model token totals, with USD, land in `.claude/costs.json`. |

`scripts/hooks/knowledge-sync.sh` runs `codegraph sync` and `graphify update`
after an edit and when a response ends; `scripts/hooks/cost-sync.sh` bills the
session. The `memory-ops` rule in `.claude/rules/memory-ops.md` makes the order
explicit: CodeGraph and Graphify before grep, the repository `MEMORY.md` before
re-deriving history. The indexes and the cost file are local to the checkout and
gitignored; nothing here is imported by the product build.

Install reference and the verified versions: [`PLAYBOOK_INSTALL.md` §4.2](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_INSTALL.md#42-code-intelligence-and-token-tools) and the [playbook README §4.4](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/README.md#44-the-ai-toolchain).

## Install

### Claude Code

```bash
/plugin marketplace add Facta-Dev/beautiful-cli
/plugin install beautiful-cli@beautiful-cli
```

### OpenAI Codex and ChatGPT

The repository ships a portable `plugin.json` with the `com.openai` interface
block. Point Codex at the repository, or package it with:

```bash
python3 scripts/package-openai-plugin.py --out beautiful-cli.zip
```

### Any agent

Copy `skills/cli-best-practices`, `skills/cli-review`, and `skills/cli-port`
into your agent's skills directory. Each skill is a `SKILL.md` plus a
`references/` digest; no runtime, no network.

## A worked example

Without the skill, an agent writes a command that works in a terminal and
fails everywhere else:

```tsx
// Without the skill: progress on stdout, a prompt in a pipe, exit 1 for usage.
async function main(): Promise<void> {
  console.log("Loading...");
  const name = await ask("Project name? ");
  const result = await sdk.app.projects.create({ name });
  console.log(`Created ${result.data.id}`);
  if (!result.ok) {
    console.error(result.error.message);
    process.exit(1);
  }
}
```

Problems: the progress and the result share stdout; `ask` prompts even when
stdin is a pipe; a usage error and a server error both exit 1; the SDK result
is read before it is checked.

With the skill, the command is headless, the output goes through one port,
and the exit code is a contract:

```tsx
// With the skill: parse → use case → output + exit code.
export async function runCreate(argv: string[], io: Container): Promise<number> {
  const parsed = CreateArgs.safeParse(argv);
  if (!parsed.success) {
    io.output.diagnostic(`error: ${parsed.error.message}\n`);
    return 2;
  }
  const result = await io.core.createProject(parsed.data);
  if (!result.ok) {
    io.output.diagnostic(`error: ${result.error.message}\n`);
    return exitCode(result.error);
  }
  io.output.data(`${result.data.id}\n`);
  return 0;
}
```

The stream, exit-code and mode contracts are in
[`skills/cli-best-practices/references/cli-contract.md`](skills/cli-best-practices/references/cli-contract.md).

## The architecture contract

```text
bin/main (fast path, mode router)
  ├─ commands (parse → core → output/exit code)  ──►  core
  ├─ tui (Ink components, keybindings)           ──►  core public API
  └─ adapters (terminal, shell, fs, secrets, config, updater)  ──►  platform
core (use cases, ports, event stream)  ──►  domain
```

| Layer | Owns | Must not import |
|---|---|---|
| **domain** | Entities, rules, pure types | `process`, `fs`, Ink, the SDK |
| **core** | Use cases, orchestration, ports, events | `@/tui`, `@/commands`, `process.*`, `fs`, `child_process` |
| **commands** | Parse, call core, map output/exit code | `@/tui`, `process.stdout` directly |
| **tui** | Ink components, keybindings, rendering | core internals, `process.exit` |
| **adapters** | Terminal, shell, fs, secrets, config, updater | UI components |
| **platform** | The only OS branch | business rules |

The unbreakable rules:

1. stdout is data; stderr is diagnostics.
2. The core never touches a terminal or `process`.
3. Commands never import `@/tui`.
4. Exit codes and output schemas are contracts.
5. Terminal state is restored on every exit path, including a crash.

## The lints config

[`lints/eslint.config.mjs`](lints/eslint.config.mjs) is a copy-in ESLint 9
flat config. It pins:

- **Layer walls:** `no-restricted-imports` for the core and commands;
  `no-restricted-globals` for `process` in the core.
- **No remote code:** `no-eval`, `no-new-func`, `no-implied-eval`,
  `no-debugger`.
- **One output path:** `no-console` (stdout goes through the output port).
- **Type discipline:** `ban-ts-comment`, `consistent-type-imports`,
  `explicit-module-boundary-types`, `no-unnecessary-type-assertion`,
  `switch-exhaustiveness-check`.
- **Async discipline:** `no-floating-promises`, `no-misused-promises`.
- **Silencing:** eslint-comments requires a description and rejects an
  unlimited disable.

[`lints/check/`](lints/README.md) is the violation harness: one deliberate
file per rule with a `// expect:<rule>` marker, plus a clean control.
[`scripts/check-lints.sh`](scripts/check-lints.sh) fails if a marked rule stays
quiet, if anything unmarked fires, or if `tsc --noEmit` fails on the same
files.

## What it does not do

- The skills contain instructions and reference text only. They make no
  network calls and collect no data ([PRIVACY.md](PRIVACY.md)).
- When a Node.js toolchain is available, the skills run `tsc`, `eslint`, and
  `vitest` on your project; without one, they work from the code alone.
- The lint config is a copy-in unit, not a dependency.
- The skills do not replace a PTY test suite or a cross-platform CI matrix;
  they tell the agent what those must prove.

## Repository layout

```text
skills/
  cli-best-practices/   SKILL.md + references/ (contract, patterns,
                        architecture, strict TypeScript)
  cli-review/           SKILL.md (report format, ranking, waived gates)
  cli-port/             SKILL.md (shell/legacy CLI → TypeScript)
lints/
  eslint.config.mjs     the drop-in
  check/                the violation harness + byte-identical config
scripts/
  check-skill.py        frontmatter, links, evals, manifests
  check-lints.sh        every pinned rule fires
  check-examples.py     TypeScript blocks compile
  examples.json         the ledger of deliberately skipped blocks
  package-openai-plugin.py
tests/                  unit, contracts, integration, e2e
examples/
  review-cli.md         a full worked review
docs/
  architecture/        eight Archify diagrams (C4, slices, auth,
                       outbox, dataflow, lifecycle) + their index + SVG exports
```

## Architecture diagrams

The repository ships eight [Archify](https://github.com/tt-a1i/archify) diagrams under
[`docs/architecture/`](docs/architecture/README.md): each is a standalone HTML page you
can open, explore and share, with a static SVG export next to it.

<p align="center">
  <img src="docs/architecture/c4-containers.svg" alt="C4 container diagram of Beautiful CLI: the caller, the command, the headless core, the SdkClient, the product API, the local state directories, the OS keystore and the stdout/stderr surfaces, framed with the build and quality gates" width="680">
</p>

| Diagram | SVG | What it shows |
|---|---|---|
| [c4-containers](docs/architecture/c4-containers.html) | [svg](docs/architecture/c4-containers.svg) | Container view: caller → command → core → `SdkClient` → product API, with the local state directories, the OS keystore and the stdout/stderr surfaces, plus the build/run/quality gates |
| [services-slices](docs/architecture/services-slices.architecture.html) | [svg](docs/architecture/services-slices.architecture.svg) | Layer topology: command/UI, the headless core use case, the typed SDK and the ports (`ConfigPort`, `SecretStorePort`, `Clock`, `Reporter`), with the lint walls that keep the domain free of process, terminal and network code |
| [auth-algorithm](docs/architecture/auth-algorithm.workflow.html) | [svg](docs/architecture/auth-algorithm.workflow.svg) | The credential and trust algorithm: flag/env/config precedence, `SecretStorePort` over the OS keystore, token refresh, the 401/403 split and the sign-out wipe |
| [outbox-algorithm](docs/architecture/outbox-algorithm.workflow.html) | [svg](docs/architecture/outbox-algorithm.workflow.svg) | The async delivery path: the command pipeline, the event stream, backpressure, retry with a bound and the exit code that reports a partial failure |
| [auth-sequence](docs/architecture/auth-sequence.sequence.html) | [svg](docs/architecture/auth-sequence.sequence.svg) | One authenticated request end to end: resolve the credential, call the SDK, refresh once on 401, map the error envelope and print the result |
| [outbox-sequence](docs/architecture/outbox-sequence.sequence.html) | [svg](docs/architecture/outbox-sequence.sequence.svg) | The async trace in time: command → core → streamed events → final envelope, with the interrupt and the flush on exit |
| [database-dataflow](docs/architecture/database-dataflow.dataflow.html) | [svg](docs/architecture/database-dataflow.dataflow.svg) | Where local state and results go: config, secrets and state directories on one side, the SDK and API on the wire, and stdout/stderr as the two output channels |
| [runtime-lifecycle](docs/architecture/runtime-lifecycle.lifecycle.html) | [svg](docs/architecture/runtime-lifecycle.lifecycle.svg) | Process runtime states: parse → validate → execute → render → exit, with the usage error, the interrupted run, the bounded retry and the success/partial-failure endings |

## Sources

- The facta CLI handbook (`PLAYBOOK_CLI.md`): headless core, streams, exit
  codes, terminal guard, modes, config, updates.
- The POSIX/Unix CLI conventions: stdout/stderr, exit status, `--help`,
  `--version`, composability.
- The Ink documentation: components, rendering, input, the terminal lifecycle.

## Contributing

Rule proposals are welcome; open an issue with the
[rule template](.github/ISSUE_TEMPLATE/propose-a-rule.yml) and a source. A
rule without a source and a failing example is a preference, not a rule. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Siblings

Beautiful CLI is part of the Beautiful series for the facta playbooks, the
21 implementations of [ai-coding-playbook](https://github.com/Facta-Dev/ai-coding-playbook):
[beautiful-android](https://github.com/Facta-Dev/beautiful-android),
[beautiful-cli-rust](https://github.com/Facta-Dev/beautiful-cli-rust),
[beautiful-desktop-gpui](https://github.com/Facta-Dev/beautiful-desktop-gpui),
[beautiful-devops](https://github.com/Facta-Dev/beautiful-devops),
[beautiful-devops-cli](https://github.com/Facta-Dev/beautiful-devops-cli),
[beautiful-devops-extension](https://github.com/Facta-Dev/beautiful-devops-extension),
[beautiful-devops-frontend](https://github.com/Facta-Dev/beautiful-devops-frontend),
[beautiful-devops-mobile](https://github.com/Facta-Dev/beautiful-devops-mobile),
[beautiful-electron](https://github.com/Facta-Dev/beautiful-electron),
[beautiful-extension](https://github.com/Facta-Dev/beautiful-extension),
[beautiful-go](https://github.com/Facta-Dev/beautiful-go),
[beautiful-ios](https://github.com/Facta-Dev/beautiful-ios),
[beautiful-j2ee](https://github.com/Facta-Dev/beautiful-j2ee),
[beautiful-mcp](https://github.com/Facta-Dev/beautiful-mcp),
[beautiful-nodejs](https://github.com/Facta-Dev/beautiful-nodejs),
[beautiful-python](https://github.com/Facta-Dev/beautiful-python),
[beautiful-qt](https://github.com/Facta-Dev/beautiful-qt),
[beautiful-react](https://github.com/Facta-Dev/beautiful-react),
[beautiful-react-native](https://github.com/Facta-Dev/beautiful-react-native),
[beautiful-rust](https://github.com/Facta-Dev/beautiful-rust).

The playbook is the normative 1 in the 1:n series; this repository is one of the
21 implementations, and every sibling ships the same three-skill shape.

## License

MIT. See [LICENSE](LICENSE).
