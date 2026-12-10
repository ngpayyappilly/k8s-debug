# Google SRE Skills

**57 tactical Cursor Agent skills** that turn Google’s SRE literature into workflows you can run in chat: design SLIs/SLOs from critical user journeys, run chaos engagements, prepare for seasonal peaks, cut pager noise, manage incidents, review resilience, ship canaries, adopt AI ops safely, and more.

This is not a book summary dump. Each skill is an **agent playbook** — principles, step-by-step workflow, decision rules, output template, anti-patterns, and links back to the canonical chapter.

> Not affiliated with Google. Guidance is original; concepts cite public materials at [sre.google](https://sre.google/).

---

## Why this exists

Google’s SRE books are excellent — and long. When you are in Cursor mid-incident, mid-RFC, or mid-onboarding, you need **executable structure**, not another chapter abstract.

| Pain | What this pack does |
|------|---------------------|
| “We should set SLOs” | `sli-slo-design` interviews CUJs first, then drafts measurable SLIs |
| “Plan chaos / game day” | `chaos-engineering` → RoE+ROI intake, dependency graph, dry plan (no live faults) |
| “Holiday / BFCM ready?” | `seasonal-peak-readiness` → dependency scorecard + GO/NO-GO |
| On-call is drowning | `alert-noise-reduction` + `pager-hygiene` → ranked fix plan |
| Incident chaos | `incident-management` + state-doc template → roles and cadence |
| Design review vibes | `nalsd-system-design` / `cascading-failures` → numbers + failure modes |
| Complex control failures | `safety-engineering-stpa-cast` → STAMP/STPA prep + UCAs |
| “Can AI auto-remediate?” | `ai-supports-sre` → autonomy levels + guardrails |
| New SRE hire | `learning-path-sre` + aspiring path → 6-week curriculum |

---

## Canonical sources

| Source | Role in this pack |
|--------|-------------------|
| [Site Reliability Engineering (1e)](https://sre.google/sre-book/table-of-contents/) | Core principles & practices |
| [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) | Implementation recipes (SLOs, burn alerts, canaries, NALSD…) |
| [Site Reliability Engineering (2e)](https://sre.google/books/) | Cloud, culture, platform engineering, **AI ↔ SRE** (2026 rewrite) |
| [Building Secure & Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/) | Security ∩ reliability, crisis, disaster planning |
| [SRE on Google Cloud](https://sre.google/cloud/) | Cloud observability / shared-responsibility flavor |

Chapter → skill mapping: [`docs/SOURCE-MAP.md`](docs/SOURCE-MAP.md).

---

## Quick start

### 1. Open the pack in Cursor

```bash
git clone https://github.com/mawero83/google-sre-skills.git
cd google-sre-skills
# Open this folder as a Cursor workspace (or add it to a multi-root workspace)
```

Skills live at `.cursor/skills/<name>/SKILL.md`. Cursor discovers them for this workspace.

### 2. Ask in natural language

You do **not** have to memorize names. Descriptions are written so the agent can match intent:

- “Design SLIs and SLOs for this checkout API the Google way”
- “Convert our 99.9% availability SLO into multi-window burn alerts”
- “Our primary gets 40 pages/night — build a noise-reduction plan”
- “IC this Sev1: roles, state doc, mitigation-first”
- “Blameless postmortem skeleton from this timeline”
- “NALSD this design: QPS, storage growth, bottlenecks”
- “Safe autonomy model for an AI rollback agent”

### 3. Or invoke by name

```text
Use the skill sli-slo-design for service payments-api.
Follow error-budget-policy next and draft the freeze rules.
```

Full index: [`docs/CATALOG.md`](docs/CATALOG.md) · machine-readable: [`docs/catalog.json`](docs/catalog.json).

### Alternate install patterns

| Pattern | When |
|---------|------|
| **This repo as workspace** | Learning, experimenting, contributing |
| **Copy `.cursor/skills/` into your app repo** | Want skills next to the service you operate |
| **Git submodule** | Share one versioned pack across many repos |
| **Symlink** `your-repo/.cursor/skills` → this pack | Local convenience without copying |

---

## What’s inside a skill

Every skill directory:

```text
.cursor/skills/<skill-name>/
├── SKILL.md       # agent instructions (frontmatter + playbook)
└── reference.md   # source map + canonical URLs
```

Typical `SKILL.md` sections:

1. **When to use** — trigger scenarios  
2. **Principles** — durable Google SRE ideas (short)  
3. **Workflow** — numbered steps the agent should run  
4. **Decision guide** — if/then forks  
5. **Output template** — markdown the agent should fill  
6. **Anti-patterns** — what not to do  
7. **Related skills** — natural next hops  
8. **Canonical references** — sre.google links  

Design goals: tactical, under ~500 lines, progressive disclosure via `reference.md`.

---

## Skill map (all 57)

Counts by domain:

| Domain | Count | Focus |
|--------|------:|-------|
| Foundations | 13 | Risk, SLOs, monitoring, alerting, toil, math |
| Operations | 9 | On-call, incidents, crisis, learning, safety science |
| Resilience | 11 | Load, overload, cascades, capacity, peaks, chaos, data, NALSD |
| Delivery | 8 | Release, canary, config, testing, automation, platforms |
| Security | 3 | Secure+reliable design, DR, security IR |
| AI & modern | 4 | AI↔SRE, cloud reliability, constrained orgs |
| Organization | 9 | Culture, hiring, engagement, change, curricula |

### Foundations

| Skill | Use when you need to… |
|-------|------------------------|
| `sre-foundations` | Explain what SRE is; start a charter |
| `value-of-reliability` | Pitch reliability ROI to leaders/finance |
| `embracing-risk` | Push back on 100% / pick a real target |
| `sli-slo-design` | Elicit CUJs; define good/valid/null SLIs and targets |
| `error-budget-policy` | Decide what happens when budget burns |
| `composing-slos` | Multiply path reliability across deps |
| `availability-math` | Turn nines into minutes and bad-event budgets |
| `monitoring-observability` | Golden signals, OTel, telemetry cost |
| `alerting-on-slos` | Multi-window multi-burn-rate pages |
| `alert-noise-reduction` | Cut false positives / pages-per-shift |
| `anomaly-detection` | Seasonal baselines, statistical alerts |
| `eliminating-toil` | Measure and automate repetitive ops |
| `simplicity` | Kill accidental complexity |

### Operations & crisis

| Skill | Use when you need to… |
|-------|------------------------|
| `on-call-excellence` | Healthy rotations, handoffs, load targets |
| `pager-hygiene` | Gate every new page (impact, runbook, owner) |
| `effective-troubleshooting` | Hypothesis-driven production debug |
| `incident-management` | IC / comms / ops lifecycle |
| `emergency-response` | Stop-the-bleeding play under pager |
| `crisis-management` | Org-wide / security+reliability crises |
| `learning-from-incidents` | Blameless postmortems + action tracking |
| `safety-engineering-stpa-cast` | STAMP/STPA/CAST prep, UCAs, control-loop hazards |
| `outage-tracking` | Trends for planning, not blame scorecards |

### Resilience & design

| Skill | Use when you need to… |
|-------|------------------------|
| `designing-for-resilience` | Progressive delivery, domains, degrade modes |
| `load-management` | LB paths, health, retry budgets |
| `handling-overload` | Shed, throttle, bound queues |
| `cascading-failures` | Break amplifying loops |
| `capacity-planning` | Demand ranges, failure domains, AI fleets |
| `seasonal-peak-readiness` | Holiday/seasonality dependency scorecard + GO/NO-GO |
| `chaos-engineering` | Dry Chaos planning: RoE/ROI, evidence graph, plans only (no execution) |
| `data-integrity` | RPO/RTO/RWO, restore tests |
| `data-pipelines` | Freshness / completeness / correctness SLIs |
| `nalsd-system-design` | Quantitative design / interview / RFC |
| `distributed-consensus-reliability` | Quorum control planes done carefully |

### Delivery & platforms

| Skill | Use when you need to… |
|-------|------------------------|
| `release-engineering` | Hermetic promote-and-rollback paths |
| `canarying-releases` | Stages, abort metrics, bake time |
| `configuration-design` | Config as prod change (validation, blast radius) |
| `testing-for-reliability` | Fault injection, emergency-path tests |
| `software-engineering-in-sre` | Protect eng time; pick high-leverage projects |
| `automation-tooling` | Autonomy levels, shadow mode, kill switches |
| `reliable-launches` | Launch checklist + abort owner |
| `platform-engineering-sre` | Paved paths and guardrails |

### Security ∩ reliability

| Skill | Use when you need to… |
|-------|------------------------|
| `security-reliability-design` | Tradeoffs where secure and available collide |
| `disaster-planning` | Prestaging, tabletops, DR drills |
| `security-incident-response` | Contain / evidence / recover with SRE discipline |

### AI & modern production

| Skill | Use when you need to… |
|-------|------------------------|
| `ai-supports-sre` | AI triage, drafts, bounded remediation |
| `sre-supports-ai` | Model/serving/accelerator SLOs & qualification |
| `cloud-reliability` | Shared responsibility, provider SLA ≠ your CUJ |
| `sre-in-diverse-environments` | Solo SRE, startup, legacy constraints |

### Organization & learning

| Skill | Use when you need to… |
|-------|------------------------|
| `sre-culture` | Generative vs blame culture interventions |
| `sre-hiring-training` | Loops, ramp to on-call, career signals |
| `sre-org-structures` | Central / embedded / hybrid |
| `sre-engagement-model` | Entry gates, outcomes, exit/pivot |
| `operational-overload` | Rescue a drowning team |
| `sre-communication` | Stakeholder clarity |
| `production-meetings` | Data-first prod review agenda |
| `organizational-change` | Pilot → expand → institutionalize |
| `learning-path-sre` | Personalized curriculum |

---

## Common playbooks (skill chains)

Use these as multi-step prompts.

### New service reliability baseline

```text
1) sli-slo-design → interview CUJs, then draft good/valid/null SLIs
2) error-budget-policy → freeze / postmortem rules
3) alerting-on-slos → fast + slow burn
4) pager-hygiene → runbooks on every page
5) reliable-launches → checklist before GA
```

### Chaos / resilience rehearsal (planning)

```text
1) sli-slo-design → steady-state metrics for the CUJ (ask if missing)
2) chaos-engineering → RoE + ROI intake; evidence-backed deps; dry plan only
3) safety-engineering-stpa-cast → control loops / UCAs when evidence supports it
4) designing-for-resilience / cascading-failures → constraints from predicted risks
# Live faults require a separate authorized executor — this pack does not run them
```

Portable contracts: [`docs/chaos/`](docs/chaos/) · [`docs/skill-foundations/`](docs/skill-foundations/).

### Seasonal / holiday peak

```text
1) seasonal-peak-readiness → demand vs proven peak + dependency scorecard
2) capacity-planning → headroom and failure domains
3) chaos-engineering → dry-run top cliffs
4) disaster-planning → war room, freeze, prestaged access
```

### Noisy on-call recovery

```text
1) on-call-excellence → measure pages/shift
2) alert-noise-reduction → classify top offenders
3) alerting-on-slos → replace threshold spam with burn
4) eliminating-toil → automate the residue
```

### Incident → learning

```text
1) emergency-response / incident-management → mitigate + state doc
2) effective-troubleshooting → hypothesis log
3) learning-from-incidents → postmortem + P0 actions
4) outage-tracking → tag class for quarterly theme
5) (complex socio-technical) safety-engineering-stpa-cast
```

### Architecture / RFC review

```text
1) nalsd-system-design → do the math
2) composing-slos → dependency budget reality check
3) designing-for-resilience + cascading-failures + handling-overload
4) simplicity → cut accidental parts
```

### AI ops adoption

```text
1) ai-supports-sre → use case + autonomy level + kill switch
2) automation-tooling → shadow mode before write access
3) If operating models/GPUs → sre-supports-ai
```

---

## Learning paths

Structured curricula (reading + skill exercises + artifacts):

| Path | Who | Doc |
|------|-----|-----|
| Aspiring | New to SRE (~6 weeks) | [`docs/learning-paths/aspiring.md`](docs/learning-paths/aspiring.md) |
| Practitioner | Working SREs (depth tracks) | [`docs/learning-paths/practitioner.md`](docs/learning-paths/practitioner.md) |
| Leader | Managers / partners / transformation | [`docs/learning-paths/leader.md`](docs/learning-paths/leader.md) |

Or ask: *“Build me a curriculum with `learning-path-sre`.”*

---

## Templates

Copy-paste artifacts in [`docs/templates/`](docs/templates/):

| Template | Pairs with |
|----------|------------|
| [`slo-document.md`](docs/templates/slo-document.md) | `sli-slo-design` |
| [`error-budget-policy.md`](docs/templates/error-budget-policy.md) | `error-budget-policy` |
| [`incident-state.md`](docs/templates/incident-state.md) | `incident-management` |
| [`postmortem.md`](docs/templates/postmortem.md) | `learning-from-incidents` |
| [`oncall-handoff.md`](docs/templates/oncall-handoff.md) | `on-call-excellence` |
| [`nalsd-worksheet.md`](docs/templates/nalsd-worksheet.md) | `nalsd-system-design` |
| [`launch-checklist.md`](docs/templates/launch-checklist.md) | `reliable-launches` |

---

## Repository layout

```text
google-sre-skills/
├── .cursor/skills/           # invocable skills (SKILL.md + reference.md)
├── docs/
│   ├── CATALOG.md            # human catalog
│   ├── catalog.json          # machine index
│   ├── SOURCE-MAP.md         # book chapter → skill
│   ├── learning-paths/       # aspiring / practitioner / leader
│   ├── templates/            # operational markdown templates
│   ├── chaos/                # Dry Chaos planning contracts (no executor)
│   └── skill-foundations/    # portable capabilities + telemetry semantics
├── README.md                 # you are here
├── llmReadme.md              # architecture notes for agents
├── AGENTS.md                 # contribution rules for agents
└── LICENSE
```

This published pack is **skills + docs only** (Markdown / YAML / JSON). No executable code ships in the repo.

---

## Design principles

1. **Tactical over encyclopedic** — workflows and decisions, not chapter paraphrases.  
2. **Canonical** — every skill points at Google public URLs where possible.  
3. **Modern** — Book 2e AI chapters, cloud, platforms, STPA/CAST included.  
4. **Agent-discoverable** — third-person descriptions with clear WHAT + WHEN.  
5. **Composable** — `related` links and playbook chains above.  
6. **Safe by default** — especially AI/automation: humans own irreversible actions.  
7. **Docs as the package** — edit `.cursor/skills/*/SKILL.md` and `docs/` directly; do not add runtime code.

---

## Develop / contribute

**Add or change a skill**

1. Edit `.cursor/skills/<name>/SKILL.md` (and `reference.md`).  
2. Update [`docs/catalog.json`](docs/catalog.json) + [`docs/CATALOG.md`](docs/CATALOG.md) if the skill is new or the description changed.  
3. Update [`docs/SOURCE-MAP.md`](docs/SOURCE-MAP.md) if it maps a new chapter.  
4. Optionally add it to a learning path.

See [`AGENTS.md`](AGENTS.md), [`CONTRIBUTING.md`](CONTRIBUTING.md), and [`llmReadme.md`](llmReadme.md).

### Quality bar for new skills

- Concrete workflow (≥5 steps) and an output template  
- At least one decision fork and three anti-patterns  
- Real related skill names  
- Description ≤1024 chars, includes trigger phrases  
- No secrets, no customer data, no verbatim book text  
- No Python / scripts / executables in the published tree

---

## FAQ

**Is this official Google content?**  
No. It teaches agents/humans how to *apply* public Google SRE ideas.

**Do I need all 57 skills loaded?**  
No. Cursor matches by description. Keep the pack; invoke what you need. For a slim install, copy only the skill folders you care about.

**Will Book 2e chapter URLs work for free?**  
Many 2e details are summarized from the [books hub](https://sre.google/books/) and [announcement](https://cloud.google.com/blog/products/devops-sre/sre-book-second-edition). 1e and Workbook chapters are freely readable on sre.google.

**Can skills change production?**  
They instruct the *agent*. Treat remediation, freezes, and security actions as human-gated unless your org explicitly allows otherwise (`ai-supports-sre`, `automation-tooling`).

**How does this relate to my company’s private SRE skills?**  
This pack is vendor-neutral and Google-SRE-oriented. Keep org-specific runbooks, ticket systems, and internal tooling in private skills and chain them after these.

---

## Attribution

Inspired by public materials from Google SRE at [sre.google](https://sre.google/) and [Building Secure & Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/). Read the books. Use these skills to **practice**.

MIT license for this repository’s original text and tooling — see [`LICENSE`](LICENSE).
