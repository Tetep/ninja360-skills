# Ninja-360 Skills

Proprietary Claude skills powering the Ninja-360 local visibility system.

**Confidential — Ninja-360 Digital Media LLC. Not for redistribution.**

## Skills

| Skill | Purpose |
|-------|---------|
| `ninja360-visibility-analyzer` | Scores 6 visibility categories, identifies competitors, classifies business type, produces diagnostics |
| `ninja360-audit-report-publisher` | Generates branded client-ready HTML audit report pages from analyzer output |
| `ninja360-visibility-execution-playbook` | Turns a completed audit into a client-specific execution/fix-it playbook |
| `ninja360-kpi-builder` | Strategic planning via the Priestley 5Ps (KPI) framework |
| `ninja360-ghl-builder` | Builds GoHighLevel assets (pipelines, workflows, calendars, forms) in Ninja-360 spec |
| `ninja360-storybrand-coach` | StoryBrand SB7 BrandScript builder and messaging coach |
| `gmb-ninja360-optimizer` | Audits and optimizes Google Business Profile media |
| `chase-hughes-deal-framing` | Sales conversation / discovery / closing prep |

## Structure

Each skill is a folder under `skills/` containing a `SKILL.md` (and supporting files where applicable).

## Workflow note

The audit chain runs: `ninja360-visibility-analyzer` → `ninja360-audit-report-publisher` → `ninja360-visibility-execution-playbook`.
