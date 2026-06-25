# Architecture — Ops Command Center

## Data flow

Skills and scheduled routines perform all writes. The dashboard never mutates source systems (read-only v1).

```
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│  Source systems     │     │  Supabase (ops.*)   │     │  Next.js dashboard  │
│  GHL, QBO, Instantly│────►│  billing.*          │────►│  Pulse, Kanban,     │
│  Stripe, Gmail      │     │  workforce_runs     │     │  Growth, Money      │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘
         ▲                            ▲
         │                            │
         └──── Python / cron routines ┘
                    (WRITE only)
```

## Writer → table map

| Routine | Source | Table |
|---------|--------|-------|
| Pipeline | CRM / lead store | `ops.pipeline_cards` |
| Instantly sync | Instantly API | `ops.growth_instantly` |
| Financials | Stripe, QuickBooks | `billing.*` → `ops.money` |
| Inbox triage | Gmail | `ops.email_threads` |
| Client status | Control-plane registry | `ops.client_projects` |
| Workforce | Each routine self-reports | `ops.workforce_runs` |

## Human gates

Actions that touch clients or money route through an approval queue before execution:

- Outbound sends
- Billing charges
- Contract / proposal dispatch

The dashboard surfaces **what needs you**; it does not auto-send in v1.

## Phased delivery (typical)

1. **Discovery** — KPI map, source inventory, architecture sketch  
2. **Automation layer** — sync jobs, Postgres schema, error logging  
3. **Dashboard** — command center UI, test period, handoff docs  
4. **Optional retainer** — connector breakage, refresh cadence, new KPIs  

## Design constraints

- One screen for the 6–12 numbers that run the day  
- Tabular numbers, provenance-friendly (figures trace to source rows)  
- Native Kanban in Postgres, not a third-party task tool as system of record  

## Pair with outbound pipeline

The growth module ([outbound-enrichment-pipeline](https://github.com/sungjunepark13/outbound-enrichment-pipeline)) feeds pipeline cards and Instantly metrics into the same read model. One engagement can ship both proof lines.
