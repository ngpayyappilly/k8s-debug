# Agent contribution guide — google-sre-skills

## Mission

Keep this the most complete, tactical Google-SRE-aligned Cursor skill pack. Prefer depth and actionability over fluff.

## Rules

1. **Skills + docs only** — the published tree is Markdown / YAML / JSON. Do **not** add or commit Python, shells, or other executables.
2. **Edit skills in place** — `.cursor/skills/<name>/SKILL.md` and `reference.md` are the source of truth.
3. **Keep indexes in sync** — update `docs/catalog.json`, `docs/CATALOG.md`, and `docs/SOURCE-MAP.md` when adding/renaming skills.
4. **Cite sources** — map skills to Book 1e / Workbook / Book 2e / BSRS.
5. **No secrets** — no API keys, no customer data in examples.
6. **No verbatim book dumps** — original tactical instructions; link to Google pages.
7. **Descriptions are discovery UX** — third person, WHAT + WHEN, trigger terms.
8. **Related skills** must use real directory names.
9. After structural changes, update `llmReadme.md` if needed.
10. **Ask, don’t invent** — skills must elicit missing RoE/CUJ/SLO/topology evidence and label `MISSING`/`UNKNOWN`.
11. **Portable capabilities** — prefer `docs/skill-foundations/capability-discovery.md` over hard-coded vendor tools.
12. **Chaos is planning-only** — never claim live execution authority from the skill alone.

## Local maintainer tooling (optional, never publish)

Generators/linters may exist only in a **gitignored** local `scripts/` / `tests/` tree for the maintainer. They must not be added to git or pushed.

## When user asks for new coverage

1. Check `docs/catalog.json` for overlap.
2. Prefer extending an existing skill’s workflow over spawning near-duplicates.
3. If genuinely new, add skill + learning-path pointer + source map row.

## Commit style

Imperative, ≤72 chars, e.g. `Add capacity-planning skill from SRE Book 2e`.
