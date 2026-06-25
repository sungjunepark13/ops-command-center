# Ops Command Center

Phased **business command center** for agency and SMB operators: one morning screen for pipeline, revenue, outreach, comms, client delivery, and whether automations actually ran.

This repo documents the architecture and module map. Application source stays private; this is the **public proof layer** for buyers and collaborators.

## What you get (phased build)

| Phase | Delivers |
|-------|----------|
| **1 — First live slice** | 6–12 KPIs mapped; one working dashboard slice (usually pipeline + one revenue or growth feed) |
| **2 — Automation layer** | Sync jobs, enrichment hooks, email triage; routines write Postgres; dashboard reads; human approval before client-facing sends or bills |
| **3 — Full command center** | Pulse bar, Kanban pipeline, growth metrics, MRR, comms queue, client health, "N need you" when jobs fail or data goes stale |

## Architecture

```
  Routines (Python / scheduled jobs)     Postgres (Supabase)          Next.js dashboard
  ─────────────────────────────────      ───────────────────          ─────────────────
  pipeline moves          ───────────►   ops.pipeline_cards      ┐
  Instantly sync          ───────────►   ops.growth_instantly    │
  Stripe / billing        ───────────►   billing.* → ops.money   ├──► read-only UI
  inbox triage            ───────────►   ops.email_threads       │    (morning screen)
  workforce self-report   ───────────►   ops.workforce_runs      ┘
```

**Principle:** routines WRITE, database holds truth, dashboard READS. Humans step in only when flagged.

Full module breakdown: [docs/architecture.md](docs/architecture.md)

## Live modules (dogfooded)

| Zone | What it shows |
|------|----------------|
| **Pulse** | Cash/MRR · pipeline this week · clients live · **N things need you** |
| **Pipeline** | Kanban: leads → clients → delivery |
| **Growth** | Instantly campaigns: sent / opens / replies |
| **Money** | MRR, revenue, gain-share recovered |
| **Comms** | Email threads triaged; drafts awaiting approval |
| **Workforce** | Last run per routine; failures surfaced |

## Stack

Next.js, Supabase/Postgres, Python sync routines, REST APIs (GHL, HubSpot, QuickBooks, Instantly, Stripe, Gmail).

## Screenshots

Add redacted dashboard screenshots under `docs/screenshots/` when publishing portfolio media. Buyers: request a 90s Loom walkthrough via Upwork.

## Related work

| Repo | Role |
|------|------|
| [outbound-enrichment-pipeline](https://github.com/sungjunepark13/outbound-enrichment-pipeline) | Growth module behind the dashboard |
| Private app repo | Full Next.js shell (not public) |

## Background

Built as internal ops dogfood before client deployments. Previously Co-Founder & CTO at Angry Digital Inc. (two B2B SaaS products, Supabase + production automations, team of five).

## Hire

[Upwork — phased command center builds](https://www.upwork.com/freelancers/~01eeb422ba265368f1)

## License

MIT — documentation and diagrams only.
