# Skill catalog

**57 skills** in `.cursor/skills/`. Invoke by asking Cursor to use the skill name, or by describing the task (descriptions are written for discovery).

| Domain | Count |
|--------|------:|
| foundations | 13 |
| operations | 9 |
| resilience | 11 |
| delivery | 8 |
| security | 3 |
| ai | 4 |
| organization | 9 |

---

## Foundations — SLOs, monitoring, toil

### `alert-noise-reduction`

Diagnose and reduce paging noise using SRE practices: symptom vs cause, actionability, dependency fan-in, flapping, and SLO-based alerting. Use when on-call is drowning, auditing alert health, or cutting false positives.

- **Sources:** Workbook Ch5; SRE Book 1e Ch6/10/11; SRE Book 2e Ch10
- **Path:** `.cursor/skills/alert-noise-reduction/SKILL.md`

### `alerting-on-slos`

Turn SLOs into actionable multi-window multi-burn-rate alerts that page on significant error-budget consumption. Use when creating burn alerts, replacing threshold spam, or tuning pages-per-shift.

- **Sources:** Workbook Ch5; SRE Book 1e Ch10
- **Path:** `.cursor/skills/alerting-on-slos/SKILL.md`

### `anomaly-detection`

Apply statistical and ML-aware anomaly approaches for SRE: baselines, seasonality, binomial error-rate intuition, and post-alert analysis. Use when tuning detectors, investigating weird metrics, or adding intelligent alerting.

- **Sources:** SRE Book 2e Ch9 + App F/G; Workbook Ch5
- **Path:** `.cursor/skills/anomaly-detection/SKILL.md`

### `availability-math`

Use availability math tactically: nines tables, downtime budgets, and error-budget arithmetic for planning and communication. Use when converting SLOs to allowed downtime/failure counts.

- **Sources:** SRE Book 1e App A; Workbook Ch2
- **Path:** `.cursor/skills/availability-math/SKILL.md`

### `composing-slos`

Compose multi-service reliability mathematically: serial vs parallel dependencies, hedging, and dependency budgets. Use when deriving platform or path SLOs from dependencies.

- **Sources:** SRE Book 2e Appendix E; Workbook Ch2 (advanced)
- **Path:** `.cursor/skills/composing-slos/SKILL.md`

### `eliminating-toil`

Identify, measure, and eliminate toil using Google SRE definitions and automation strategy. Use when on-call is drowning in repetitive work, planning automation, or defending engineering time.

- **Sources:** SRE Book 1e Ch5/7; Workbook Ch6; SRE Book 2e Ch13
- **Path:** `.cursor/skills/eliminating-toil/SKILL.md`

### `embracing-risk`

Apply Google SRE risk thinking: reliability targets below 100%, cost of reliability, and risk as a product decision. Use when setting targets, debating uptime goals, or pushing back on perfectionism.

- **Sources:** SRE Book 1e Ch3; SRE Book 2e (risk themes)
- **Path:** `.cursor/skills/embracing-risk/SKILL.md`

### `error-budget-policy`

Draft and enforce Google-style error budget policies that balance feature velocity with reliability: freezes, postmortem triggers, and planning inputs. Use when defining what happens when an SLO is missed.

- **Sources:** Workbook App B; Workbook Ch2; SRE Book 1e Ch3–4
- **Path:** `.cursor/skills/error-budget-policy/SKILL.md`

### `monitoring-observability`

Design monitoring and observability the Google SRE way: four golden signals, telemetry vs analytics, OpenTelemetry, customer-centric monitoring, and value-vs-cost of data. Use when building dashboards, instrumentation plans, or observability architecture.

- **Sources:** SRE Book 1e Ch6; Workbook Ch4; SRE Book 2e Ch9
- **Path:** `.cursor/skills/monitoring-observability/SKILL.md`

### `simplicity`

Apply Google SRE simplicity principles to design and operations: reduce essential vs accidental complexity, kill unused features, and prefer boring reliable designs. Use when reviewing architecture, killing complexity, or NALSD tradeoffs.

- **Sources:** SRE Book 1e Ch9; Workbook Ch7
- **Path:** `.cursor/skills/simplicity/SKILL.md`

### `sli-slo-design`

Design customer-centric SLIs and SLOs from critical user journeys using Google SRE guidance: elicit CUJs, define good/total/null events, pick measurement points, set foundational targets, and draft SLO docs. Use when creating or revising SLIs/SLOs, writing SLO docs, or choosing what to measure.

- **Sources:** SRE Book 1e Ch4; Workbook Ch2–3 + App A; SRE Book 2e Ch8
- **Path:** `.cursor/skills/sli-slo-design/SKILL.md`

### `sre-foundations`

Teach and apply core Google SRE foundations: reliability as a feature, software engineering applied to operations, sociotechnical systems, and when SRE is the right model. Use when onboarding SREs, explaining what SRE is, framing reliability work, or starting a learning path.

- **Sources:** SRE Book 1e Ch1–2; SRE Book 2e Ch1–3; Workbook Ch1
- **Path:** `.cursor/skills/sre-foundations/SKILL.md`

### `value-of-reliability`

Quantify and communicate the business value of reliability and the cost of unreliability for customers, finance, and engineering velocity. Use when pitching SRE investment, justifying error budgets, or writing exec briefs.

- **Sources:** SRE Book 2e Ch2
- **Path:** `.cursor/skills/value-of-reliability/SKILL.md`

---

## Operations — on-call, incidents, learning

### `crisis-management`

Manage organizational crises spanning reliability and security: prestaging, crisis comms, cross-functional command, and aftermath — from Building Secure & Reliable Systems. Use for wide-impact disasters and security crises.

- **Sources:** Building Secure & Reliable Systems Ch16–18
- **Path:** `.cursor/skills/crisis-management/SKILL.md`

### `effective-troubleshooting`

Run structured troubleshooting: problem statement, hypothesis tree, divide-and-conquer, and evidence logging per Google SRE. Use during incidents or deep production debugging.

- **Sources:** SRE Book 1e Ch12
- **Path:** `.cursor/skills/effective-troubleshooting/SKILL.md`

### `emergency-response`

Execute emergency response playbooks: what to do when paged, prioritization under stress, and safe emergency changes. Use for Sev-level events and emergency rollouts.

- **Sources:** SRE Book 1e Ch13; SRE Book 2e Ch14 (emergency rollouts)
- **Path:** `.cursor/skills/emergency-response/SKILL.md`

### `incident-management`

Run Google-style incident management: roles (IC, comms, ops), severity, lifecycle detection→triage→investigate→mitigate→resolve→learn, and state documents. Use for live incidents and process design.

- **Sources:** SRE Book 1e Ch14 + App C; Workbook Ch9; SRE Book 2e Ch10
- **Path:** `.cursor/skills/incident-management/SKILL.md`

### `learning-from-incidents`

Run blameless postmortems and learning systems: action items that fix systems not people, CAST/systems thinking awareness, and follow-through. Use after incidents and when improving learning culture.

- **Sources:** SRE Book 1e Ch15 + App D; Workbook Ch10; SRE Book 2e Ch11–12
- **Path:** `.cursor/skills/learning-from-incidents/SKILL.md`

### `on-call-excellence`

Design healthy on-call: load targets, escalation, handoffs, compensation of cognitive load, and sustainable rotations per Google SRE. Use when creating schedules, fixing burnout, or reviewing on-call health.

- **Sources:** SRE Book 1e Ch11; Workbook Ch8; SRE Book 2e Ch10
- **Path:** `.cursor/skills/on-call-excellence/SKILL.md`

### `outage-tracking`

Track outages for trends: taxonomy, budget impact, and planning inputs per Google SRE. Use for reliability reporting and quarterly planning.

- **Sources:** SRE Book 1e Ch16; Workbook App C
- **Path:** `.cursor/skills/outage-tracking/SKILL.md`

### `pager-hygiene`

Establish pager hygiene standards: what deserves a page, runbook links, ownership, severity, and handoff quality. Use as a lightweight companion to alert-noise-reduction and on-call-excellence.

- **Sources:** SRE Book 1e Ch10–11; Workbook Ch5/8
- **Path:** `.cursor/skills/pager-hygiene/SKILL.md`

### `safety-engineering-stpa-cast`

Apply STAMP/STPA/CAST safety engineering for hazard analysis and richer postmortems: model control loops, unsafe control actions, process-model flaws, and feedback blind spots beyond linear root cause. Use for complex incident learning, proactive change safety, and preparing STAMP-ready evidence.

- **Sources:** SRE Book 2e Ch12
- **Path:** `.cursor/skills/safety-engineering-stpa-cast/SKILL.md`

---

## Resilience — load, failure, data, design

### `capacity-planning`

Plan capacity the modern Google SRE way: demand forecasting, uncertainty, failure domains, shared-dependency cliffs, efficiency, and AI-era accelerator constraints. Use for capacity reviews, launches, seasonal peaks, and resource risk.

- **Sources:** SRE Book 2e Ch15; SRE Book 1e (related load chapters)
- **Path:** `.cursor/skills/capacity-planning/SKILL.md`

### `cascading-failures`

Detect and break cascading failures: latency death spirals, retry storms, shared fate, and recovery strategies from Google SRE. Use during incidents with amplifying failure or design reviews for cascade risk.

- **Sources:** SRE Book 1e Ch22; SRE Book 2e Ch17
- **Path:** `.cursor/skills/cascading-failures/SKILL.md`

### `chaos-engineering`

Plan Dry Chaos / resilience engagements safely: intake RoE and ROI, discover evidence-backed dependencies, design falsifiable hypotheses, and produce auditable experiment plans without executing faults. Use for chaos planning, game days, blast-radius reviews, or readiness before any isolated/nonprod/prod run.

- **Sources:** SRE Book 1e Ch17 (testing themes); SRE Book 2e Ch14/17; Google Cloud chaos engineering guidance; Principles of Chaos Engineering; Project Dry Chaos methodology (planning-only; not vendor-endorsed)
- **Path:** `.cursor/skills/chaos-engineering/SKILL.md`

### `data-integrity`

Protect data integrity and recoverability: RPO/RTO/RWO, backups vs snapshots, restore testing, and 'what you read is what you wrote'. Use for data risk reviews and backup strategy.

- **Sources:** SRE Book 1e Ch26; SRE Book 2e Ch16
- **Path:** `.cursor/skills/data-integrity/SKILL.md`

### `data-pipelines`

Design reliable data/processing pipelines: correctness, freshness, completeness, late data, and idempotency per Google SRE. Use for ETL/stream reliability and pipeline SLOs.

- **Sources:** SRE Book 1e Ch25; Workbook Ch13
- **Path:** `.cursor/skills/data-pipelines/SKILL.md`

### `designing-for-resilience`

Design resilient products using Google SRE 2e principles: progressive rollout, defense in depth, failure domains, overload controls, data resilience, and emergency modes. Use for architecture reviews and reliability design decisions.

- **Sources:** SRE Book 2e Ch17; SRE Book 1e Ch21–22
- **Path:** `.cursor/skills/designing-for-resilience/SKILL.md`

### `distributed-consensus-reliability`

Reason about distributed consensus for reliability: when to use Paxos/Raft style systems, failure modes, and operational risks from Google SRE. Use when designing strongly consistent control planes or debugging quorum pain.

- **Sources:** SRE Book 1e Ch23
- **Path:** `.cursor/skills/distributed-consensus-reliability/SKILL.md`

### `handling-overload`

Prevent and handle overload: load shedding, throttling, queue management, and graceful degradation per Google SRE. Use when systems melt under traffic or retries, or designing anti-overload controls.

- **Sources:** SRE Book 1e Ch21; SRE Book 2e Ch15/17; Workbook Ch11
- **Path:** `.cursor/skills/handling-overload/SKILL.md`

### `load-management`

Apply load balancing and load management practices from Google SRE: frontend and datacenter LB concepts, healthy traffic shaping, and Workbook load guidance. Use when designing traffic systems or fixing imbalanced load.

- **Sources:** SRE Book 1e Ch19–20; Workbook Ch11
- **Path:** `.cursor/skills/load-management/SKILL.md`

### `nalsd-system-design`

Practice Non-Abstract Large System Design (NALSD): quantitative design with back-of-envelope capacity, bottlenecks, and iterative refinement from the SRE Workbook. Use for design interviews, RFCs, and capacity-aware design.

- **Sources:** Workbook Ch12
- **Path:** `.cursor/skills/nalsd-system-design/SKILL.md`

### `seasonal-peak-readiness`

Prepare for holidays, seasonality, and campaign peaks: dependency scorecards, proven-vs-forecast volume, freeze/war-room discipline, staggered scale, and GO/NO-GO abort criteria. Use for Black Friday/Cyber Monday, year-end, or any correlated traffic surge readiness review.

- **Sources:** SRE Book 2e Ch15 (capacity); SRE Book 1e Ch21–22 (overload/cascades); SRE Book 2e Ch17 (resilience design); Building Secure & Reliable Systems (disaster prestaging themes)
- **Path:** `.cursor/skills/seasonal-peak-readiness/SKILL.md`

---

## Delivery — release, config, automation, platforms

### `automation-tooling`

Decide what to automate and how: levels of automation, incremental approach, pitfalls, and human factors from Google SRE. Use when building ops automation, Autopilot-style systems, or AI ops agents.

- **Sources:** SRE Book 1e Ch7; SRE Book 2e Ch13/21
- **Path:** `.cursor/skills/automation-tooling/SKILL.md`

### `canarying-releases`

Design and evaluate canaries: metrics, blast radius, abort criteria, and automation from the SRE Workbook. Use before risky prod changes and when building progressive delivery.

- **Sources:** Workbook Ch16; SRE Book 2e Ch14/17
- **Path:** `.cursor/skills/canarying-releases/SKILL.md`

### `configuration-design`

Design safe configuration systems: validation, separation of config/code risks, rollout of config, and avoiding dangerous defaults — from the SRE Workbook. Use for config platform design and config-caused outages.

- **Sources:** Workbook Ch14–15
- **Path:** `.cursor/skills/configuration-design/SKILL.md`

### `platform-engineering-sre`

Apply platform engineering through an SRE lens: paved paths, guardrails, cognitive load, and shift-down — from SRE Book 2e. Use when building internal platforms and developer reliability paths.

- **Sources:** SRE Book 2e Ch18
- **Path:** `.cursor/skills/platform-engineering-sre/SKILL.md`

### `release-engineering`

Apply Google release engineering: repeatable builds, hermeticity, policy as code, and separation of release roles. Use when improving CI/CD reliability and release process design.

- **Sources:** SRE Book 1e Ch8; SRE Book 2e Ch14
- **Path:** `.cursor/skills/release-engineering/SKILL.md`

### `reliable-launches`

Run reliable product launches at scale using Google launch coordination practices: checklists, capacity, flags, and criteria. Use for big launches and production readiness style gates.

- **Sources:** SRE Book 1e Ch27 + App E; SRE Book 2e Ch7/20 themes
- **Path:** `.cursor/skills/reliable-launches/SKILL.md`

### `software-engineering-in-sre`

Balance software engineering and operations in SRE: project selection, production excellence software, and avoiding pure ticket hell — from Google SRE. Use when planning SRE roadmaps and engineering allocation.

- **Sources:** SRE Book 1e Ch18; SRE Book 2e Ch13
- **Path:** `.cursor/skills/software-engineering-in-sre/SKILL.md`

### `testing-for-reliability`

Build a reliability testing strategy: unit→integration→canary→fault injection→DR, plus emergent agentic testing themes from SRE Book 2e. Use when improving test strategy for production confidence.

- **Sources:** SRE Book 1e Ch17; SRE Book 2e Ch14
- **Path:** `.cursor/skills/testing-for-reliability/SKILL.md`

---

## Security ∩ reliability

### `disaster-planning`

Create pragmatic disaster plans: prestaging, DR tests, roles, and scenario playbooks from Building Secure & Reliable Systems. Use for DR programs and wide-scale outage preparedness.

- **Sources:** Building Secure & Reliable Systems Ch16; SRE Book 1e testing/DR themes
- **Path:** `.cursor/skills/disaster-planning/SKILL.md`

### `security-incident-response`

Respond to security crises with reliability in mind: contain, communicate, preserve evidence, eradicate, and recover — coordinated with SRE incident process. Use for suspected compromise and security+reliability incidents.

- **Sources:** Building Secure & Reliable Systems Ch17–18; SRE Book 2e Ch22 examples
- **Path:** `.cursor/skills/security-incident-response/SKILL.md`

### `security-reliability-design`

Design systems that are both secure and reliable using Building Secure & Reliable Systems: tradeoffs, least privilege, resilience to attack, and lifecycle integration. Use when security and reliability requirements collide.

- **Sources:** Building Secure & Reliable Systems
- **Path:** `.cursor/skills/security-reliability-design/SKILL.md`

---

## AI, cloud & modern production

### `ai-supports-sre`

Use AI as an SRE force multiplier safely: triage assistance, telemetry interrogation, toil reduction, and bounded autonomy — from SRE Book 2e Ch21. Use when adopting AI ops tools or agentic incident helpers.

- **Sources:** SRE Book 2e Ch21; SRE Book 2e Ch10 (AI in IR)
- **Path:** `.cursor/skills/ai-supports-sre/SKILL.md`

### `cloud-reliability`

Apply SRE in cloud and hybrid environments: shared responsibility, managed services, multi-cloud observability, and platform trends from Google SRE 2e and sre.google/cloud. Use for cloud architecture and ops model design.

- **Sources:** SRE Book 2e Ch3/22; https://sre.google/cloud/
- **Path:** `.cursor/skills/cloud-reliability/SKILL.md`

### `sre-in-diverse-environments`

Adapt SRE practices for startups, solo SRE, hybrid/legacy, and constrained orgs — from SRE Book 2e Ch22. Use when classic Google-scale patterns do not fit and you need pragmatic reliability.

- **Sources:** SRE Book 2e Ch22; Workbook Ch1/19–21
- **Path:** `.cursor/skills/sre-in-diverse-environments/SKILL.md`

### `sre-supports-ai`

Operate AI/ML systems reliably: AI SLOs, accelerator capacity, model qualification, observability of nondeterministic systems, and safety — from SRE Book 2e Ch20. Use when productionizing models/agents/GPU fleets.

- **Sources:** SRE Book 2e Ch20
- **Path:** `.cursor/skills/sre-supports-ai/SKILL.md`

---

## Organization, culture & learning paths

### `learning-path-sre`

Guide an SRE learning path from Google canonical books through practical skills in this pack: sequenced study + practice projects. Use when onboarding, self-study, or building a curriculum.

- **Sources:** SRE Book 1e; Workbook; SRE Book 2e; BSRS
- **Path:** `.cursor/skills/learning-path-sre/SKILL.md`

### `operational-overload`

Detect and recover from operational overload: interrupts, paging load, and embedding SRE to recover — from Google SRE. Use when a team is drowning.

- **Sources:** Workbook Ch17; SRE Book 1e Ch29–30
- **Path:** `.cursor/skills/operational-overload/SKILL.md`

### `organizational-change`

Drive organizational change for SRE adoption: stakeholders, incremental change, and resistance handling from the SRE Workbook. Use for transformations and reliability programs.

- **Sources:** Workbook Ch21; SRE Book 2e Ch4/6
- **Path:** `.cursor/skills/organizational-change/SKILL.md`

### `production-meetings`

Run effective production meetings using Google SRE agendas: SLO health, incidents, risks, and actions. Use for weekly/biweekly prod reviews.

- **Sources:** SRE Book 1e App F; SRE Book 1e Ch31
- **Path:** `.cursor/skills/production-meetings/SKILL.md`

### `sre-communication`

Improve SRE communication and collaboration: production meetings, stakeholder updates, and cross-team clarity from Google SRE. Use for meeting design and stakeholder management.

- **Sources:** SRE Book 1e Ch31 + App F; Workbook processes chapters
- **Path:** `.cursor/skills/sre-communication/SKILL.md`

### `sre-culture`

Build generative reliability culture: psychological safety, learning, Westrum typology, and DORA-aligned practices from SRE Book 2e. Use when culture blocks SRE adoption or blameless learning.

- **Sources:** SRE Book 2e Ch4; Workbook Ch10/21
- **Path:** `.cursor/skills/sre-culture/SKILL.md`

### `sre-engagement-model`

Design SRE engagement models: PRR-style gates, tiered engagement, outcomes-focused partnerships, and exit criteria — from Workbook and Book 2e. Use when taking on or offboarding services.

- **Sources:** Workbook Ch18; SRE Book 2e Ch7; SRE Book 1e Ch32
- **Path:** `.cursor/skills/sre-engagement-model/SKILL.md`

### `sre-hiring-training`

Hire and train SREs using Google-inspired attributes, antipatterns, and career paths from SRE Book 2e and classic onboarding chapters. Use for hiring loops, ramp plans, and career frameworks.

- **Sources:** SRE Book 2e Ch5; SRE Book 1e Ch28
- **Path:** `.cursor/skills/sre-hiring-training/SKILL.md`

### `sre-org-structures`

Choose SRE organizational structures: centralized, embedded, hybrid, and maturity models from SRE Book 2e. Use when designing or reorging SRE.

- **Sources:** SRE Book 2e Ch6; Workbook Ch20
- **Path:** `.cursor/skills/sre-org-structures/SKILL.md`

---
