# Credits

Provenance for agents in this directory that are adapted from external
methodologies, in the same convention as the adapted skills' `CREDITS.md`
files (see `.claude/skills/*/CREDITS.md`). One row per adapted agent.

| Artifact | Source | License | Customization |
|---|---|---|---|
| `cli-ergonomics-reviewer.md` | ei2 package [`specialist-engineering`](https://facta.dev/products/ei2) — the "Engineering Specialist — Role-Family Archetype" methodology (apply/audit modes) | MIT (Facta Knowledge Database) | Facta-Dev kept the source methodology — the shared operating model graded as critical rules and success gates, the 0–3 natural-fit scoring with the 1–2 highest-fit selection, named skips and the no-over-grading rule, the Satisfied/Violated/Not-Applicable audit marks with quoted evidence, the remediation drawn from the broken contract, the recommended-next section and the honesty guardrail against fabricated claims — and re-anchored every rule to this pack's contract (`PLAYBOOK_CLI.md` §2.1–§2.2, §4.1–§4.6, §5.2–§5.3 and the `cli-best-practices` / `cli-review` skills' sections), collapsed the eight engineering role families into five command-surface tiers, dropped the ei2 plumbing (skills, slash commands, MCP connectors, the ML/mobile/devops role specialties that do not apply to a CLI surface) and set the [BLOCK]/[WARN]/[OK] + file:line + smallest-fix output contract the pack's client reviewers already ship. |

Upstream license (MIT):

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the "Software"),
> to deal in the Software without restriction, including without limitation
> the rights to use, copy, modify, merge, publish, distribute, sublicense,
> and/or sell copies of the Software, and to permit persons to whom the
> Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in
> all copies or substantial portions of the Software.
