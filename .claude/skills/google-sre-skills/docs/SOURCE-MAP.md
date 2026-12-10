# Source map — Google SRE literature → skills

## Canonical hubs

| Resource | URL |
|----------|-----|
| SRE Book 1e TOC | https://sre.google/sre-book/table-of-contents/ |
| SRE Workbook TOC | https://sre.google/workbook/table-of-contents/ |
| SRE Books (incl. 2e) | https://sre.google/books/ |
| SRE Book 2e announcement | https://cloud.google.com/blog/products/devops-sre/sre-book-second-edition |
| Building Secure & Reliable Systems | https://google.github.io/building-secure-and-reliable-systems/ |
| SRE on Google Cloud | https://sre.google/cloud/ |

## SRE Book 1e → skills

| Chapter | Skill(s) |
|---------|----------|
| 1–2 Introduction / prod env | `sre-foundations` |
| 3 Embracing Risk | `embracing-risk`, `availability-math` |
| 4 SLOs | `sli-slo-design`, `error-budget-policy` |
| 5 Toil | `eliminating-toil` |
| 6 Monitoring | `monitoring-observability` |
| 7 Automation | `automation-tooling` |
| 8 Release Engineering | `release-engineering` |
| 9 Simplicity | `simplicity` |
| 10 Practical Alerting | `alerting-on-slos`, `pager-hygiene` |
| 11 On-Call | `on-call-excellence` |
| 12 Troubleshooting | `effective-troubleshooting` |
| 13 Emergency Response | `emergency-response` |
| 14 Managing Incidents | `incident-management` |
| 15 Postmortems | `learning-from-incidents` |
| 16 Tracking Outages | `outage-tracking` |
| 17 Testing | `testing-for-reliability` |
| 18 Software Eng in SRE | `software-engineering-in-sre` |
| 19–20 Load Balancing | `load-management` |
| 21 Overload | `handling-overload` |
| 22 Cascading Failures | `cascading-failures` |
| 23 Consensus | `distributed-consensus-reliability` |
| 25 Pipelines | `data-pipelines` |
| 26 Data Integrity | `data-integrity` |
| 27 Launches | `reliable-launches` |
| 28–30 Onboarding / interrupts / overload | `sre-hiring-training`, `operational-overload` |
| 31 Communication | `sre-communication`, `production-meetings` |
| 32 Engagement | `sre-engagement-model` |
| App A Availability Table | `availability-math` |
| App C–F examples | templates + incident/postmortem skills |

## Workbook → skills

| Chapter | Skill(s) |
|---------|----------|
| 1 SRE ↔ DevOps | `sre-foundations`, `sre-in-diverse-environments` |
| 2–3 Implementing SLOs | `sli-slo-design`, `composing-slos` |
| 4 Monitoring | `monitoring-observability` |
| 5 Alerting on SLOs | `alerting-on-slos`, `alert-noise-reduction` |
| 6 Toil | `eliminating-toil` |
| 7 Simplicity | `simplicity` |
| 8 On-Call | `on-call-excellence` |
| 9 Incident Response | `incident-management` |
| 10 Postmortems | `learning-from-incidents` |
| 11 Managing Load | `load-management`, `handling-overload` |
| 12 NALSD | `nalsd-system-design` |
| 13 Pipelines | `data-pipelines` |
| 14–15 Configuration | `configuration-design` |
| 16 Canarying | `canarying-releases` |
| 17 Overload recovery | `operational-overload` |
| 18 Engagement | `sre-engagement-model` |
| 20 Team lifecycles | `sre-org-structures` |
| 21 Org change | `organizational-change` |
| App A–B SLO + policy examples | `sli-slo-design`, `error-budget-policy` + templates |

## SRE Book 2e → skills

| Chapter (2e) | Skill(s) |
|--------------|----------|
| 1 Modeling SRE | `sre-foundations` |
| 2 Value of Reliability | `value-of-reliability` |
| 3 Trends / cloud / platforms | `cloud-reliability`, `platform-engineering-sre` |
| 4 Culture | `sre-culture` |
| 5 Hiring / training | `sre-hiring-training` |
| 6 Org structures | `sre-org-structures` |
| 7 Engagement models | `sre-engagement-model` |
| 8 SLOs | `sli-slo-design`, `composing-slos` |
| 9 Observability | `monitoring-observability`, `anomaly-detection` |
| 10 Incident + on-call | `incident-management`, `on-call-excellence`, `ai-supports-sre` |
| 11 Learning from incidents | `learning-from-incidents` |
| 12 STPA / CAST | `safety-engineering-stpa-cast` |
| 13 Automation | `automation-tooling`, `eliminating-toil` |
| 14 Testing | `testing-for-reliability`, `canarying-releases`, `chaos-engineering` |
| 15 Capacity | `capacity-planning`, `seasonal-peak-readiness` |
| 16 Data management | `data-integrity` |
| 17 Designing for resilience | `designing-for-resilience`, `chaos-engineering` |
| 18 Platform engineering | `platform-engineering-sre` |
| 20 How SRE Supports AI | `sre-supports-ai` |
| 21 How AI Supports SRE | `ai-supports-sre` |
| 22 Diverse environments | `sre-in-diverse-environments` |
| App E–G math / stats | `composing-slos`, `anomaly-detection`, `availability-math` |

## Building Secure & Reliable Systems → skills

| Theme | Skill(s) |
|-------|----------|
| Intersection security↔reliability | `security-reliability-design` |
| Disaster planning | `disaster-planning`, `seasonal-peak-readiness` |

## External companion sources → skills

| Resource | Skill(s) |
|----------|----------|
| [Principles of Chaos Engineering](https://principlesofchaos.org/) | `chaos-engineering` (engineering reference) |
| [Getting started with chaos engineering (Google Cloud)](https://cloud.google.com/blog/products/devops-sre/getting-started-with-chaos-engineering) | `chaos-engineering` (engineering reference) |
| [AWS FIS stop conditions](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html) | `chaos-engineering` (abort-gate design reference) |
| Project Dry Chaos planning docs (`docs/chaos/`) | `chaos-engineering` (project-specific; not vendor-endorsed) |
| `docs/skill-foundations/*` | All skills (capability binding + telemetry semantics) |
| Crisis management | `crisis-management` |
| Security incident aftermath | `security-incident-response` |
