# llmReadme — google-sre-skills

Machine-oriented guide for agents continuing work on this repository.

## Purpose

Cursor Agent skill pack encoding Google SRE practices (Book 1e, Workbook, Book 2e, Building Secure & Reliable Systems) as invocable skills under `.cursor/skills/*/SKILL.md`.

## Architecture (published)

```
.cursor/skills/<name>/SKILL.md   # agent playbooks (source of truth)
.cursor/skills/<name>/reference.md
docs/catalog.json                # machine index
docs/CATALOG.md                  # human catalog
docs/SOURCE-MAP.md               # literature → skill
docs/templates/                  # operational templates
docs/chaos/                      # Dry Chaos planning contracts + schemas
docs/skill-foundations/          # portable capabilities + telemetry semantics
```

**No executable code in the published pack.** Do not add `.py`, shells, or apps to commits.

## Skill contract

Every skill directory MUST contain:

- `SKILL.md` with YAML frontmatter:
  - `name`: lowercase hyphenated, ≤64 chars, matches directory
  - `description`: third person, WHAT + WHEN, ≤1024 chars
- `reference.md`: source map + links (one level deep from SKILL.md)

Body sections (stable): When to use, Principles, Workflow, Decision guide, Output template, Anti-patterns, Related skills, Canonical references, Agent notes.

## Domains (taxonomy)

`foundations` | `operations` | `resilience` | `delivery` | `security` | `ai` | `organization`

Note: `cloud-reliability` and `sre-in-diverse-environments` may be grouped under domain `ai` in the catalog for “modern” grouping.

## Adding a skill

1. Create `.cursor/skills/<name>/SKILL.md` + `reference.md`.
2. Update `docs/catalog.json` and `docs/CATALOG.md`.
3. Update `docs/SOURCE-MAP.md` if mapping a Google chapter.
4. Optionally add to `docs/learning-paths/`.

## Quality bar

- Tactical: actionable steps, not chapter abstracts.
- Prefer Google public URLs on sre.google / google.github.io.
- Book 2e content may lack free chapter URLs — link books hub + Cloud blog.
- Cross-link `related` skills by exact directory name.
- Keep `SKILL.md` under ~500 lines.
- Ask for missing inputs; label `MISSING` / `UNKNOWN`; never invent evidence.

## Notable skill contracts (agents)

- `sli-slo-design`: **elicit CUJs before inventing SLIs**; good/valid/null semantics; foundational targets.
- `chaos-engineering`: **planning-only** (`DRY_ANALYSIS` default). Ask for missing RoE/ROI; never invent topology/SLOs; never emit `EXECUTION_AUTHORIZED`. Details in `docs/chaos/` + `docs/skill-foundations/`.
- `seasonal-peak-readiness`: dependency scorecard; deps-before-callers; GO/CONDITIONAL/NO-GO.
- `safety-engineering-stpa-cast`: collect prep inputs; four UCA types; process-model / feedback blind spots.

## Shared foundations

| Doc | Role |
|-----|------|
| `docs/skill-foundations/capability-discovery.md` | Semantic capabilities + binding states |
| `docs/skill-foundations/telemetry-semantics.md` | Signal-aware metrics/logs/traces rules |
| `docs/skill-foundations/evidence-contract.md` | Portable evidence envelope |
| `docs/skill-foundations/PORTABILITY_AUDIT.md` | Alias/telemetry audit log |

## Non-goals

- Not an employer-specific playbook (no hardcoding of private tools or internal wiki IDs).
- Not a verbatim mirror of Google books (copyright).
- Not executable production remediations without human confirmation (see `ai-supports-sre`).
- Not a chaos execution platform (planning contracts only).

## Key external sources

- https://sre.google/sre-book/table-of-contents/
- https://sre.google/workbook/table-of-contents/
- https://sre.google/books/
- https://google.github.io/building-secure-and-reliable-systems/
- https://cloud.google.com/blog/products/devops-sre/sre-book-second-edition
- https://sre.google/cloud/
