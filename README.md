![Company Operations Control Tower](assets/control-tower-banner.svg)

# Chen Pipi

I build company operations control tower systems for manufacturing teams.

My work turns ERP facts into clean/mart data, operating judgment, action queues, evidence review, and human-confirmed decisions.

中文定位：

> 我把制造业公司的日常运营判断，沉淀成可运行、可复核、可迁移的公司运营控制塔。

## Current Focus

**[Company Operations Control Tower](https://github.com/pipi-manufacturing-ai/company-operations-control-tower)** is the main project.

It is not a generic BI dashboard. It is an operating layer for manufacturing companies that already have ERP data, but still rely on people to download reports, merge spreadsheets, reconcile versions, explain exceptions, and chase daily actions.

The first deep slice is procurement and inventory: shortage warnings, order timing, review queues, data freshness, and evidence-backed manual follow-up. This is only one module of the control tower.

## What I Am Building

- Manufacturing operations control tower architecture.
- Read-only ERP-to-clean/mart workflows.
- Cross-domain action queues for daily operations.
- Human-review boundaries for procurement, inventory, delivery, inbound, customs, and cost-reduction scenarios.
- Public-safe demo packages and reusable Codex Skills distilled from real work.

## What I Do Not Claim

- I do not publish real company data.
- I do not auto-purchase, auto-pay, or write back to ERP.
- I do not use AI to bypass human business approval.
- I do not promise fixed ROI without validated evidence.
- I do not treat a dashboard as a replacement for operating responsibility.

## Pinned Repositories

| Repository | Role | Status |
| --- | --- | --- |
| [`company-operations-control-tower`](https://github.com/pipi-manufacturing-ai/company-operations-control-tower) | Flagship control tower concept, architecture, demo contracts, and public-safe product notes | Public-safe draft |
| `manufacturing-agent-skills` | Reusable Codex Skills and workflow rules for manufacturing operations, BP writing, agent design, and review gates | Local draft, not published yet |
| `manufacturing-ops-public-lab` | Public-safe demo datasets, data contracts, example action queues, and sanitized case notes | Local draft, not published yet |

## Useful Boundary

```text
ERP has facts.
Operations need judgment.
Control tower converts facts into reviewable action.
Humans still own the final decision.
```

That boundary is the point.
