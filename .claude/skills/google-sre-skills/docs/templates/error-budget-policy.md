# Error budget policy — {{service_name}}

**Applies to SLOs:** {{slo_doc_link}}  
**Window:** {{window}}

## Green path

If all objectives are within budget over the window, releases (including data/config changes) proceed per the normal release policy.

## Red path

If **any** objective has exhausted its error budget for the preceding window:

1. Halt changes other than **P0** user-visible breaks and **security** fixes.
2. Focus engineering capacity on reliability until back within SLO.
3. Escalate to {{escalation_role}} if freeze disputes arise.

## Postmortem triggers

- A single incident consumes **>{{pct|20}}%** of the window budget → mandatory postmortem with ≥1 P0 action item.
- A single **class** of outage consumes **>{{pct|20}}%** of budget over a quarter → P0 item on next quarterly plan.

## Exceptions

List narrowly. Every exception needs owner + expiry.

| Exception | Owner | Expiry |
|-----------|-------|--------|
| | | |

## Sign-off

| Role | Name | Date |
|------|------|------|
| SRE | | |
| Engineering | | |
| Product | | |
