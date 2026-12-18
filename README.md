# Async Waterfall Phone Enrichment with Hard Spend Guardrails

[![CI](https://github.com/alabahri/n8n-async-phone-enrichment-spend-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/alabahri/n8n-async-phone-enrichment-spend-guard/actions/workflows/ci.yml)
![n8n](https://img.shields.io/badge/n8n-2_Workflows-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Async Backoff](https://img.shields.io/badge/Polling-20s_→_40s_→_60s-3B82F6?style=flat-square)
![Spend Cap](https://img.shields.io/badge/Spend_Cap-10k_Credits%2FMo-F59E0B?style=flat-square)
![Nodes](https://img.shields.io/badge/Total_Nodes-23-10B981?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-1E293B?style=flat-square)

A **23-node automated phone enrichment engine** running every 15 minutes during business hours with **3-stage exponential backoff polling (`20s → 40s → 60s`)**, **mobile-first number ranking**, a **hard monthly API spend cap (`10,000 credits/mo`)**, and a companion **daily low-balance Slack watchdog**.

---

## The Business Problem

Third-party phone enrichment APIs are slow, asynchronous, and expensive when misconfigured:
- Synchronous polling hammers APIs or times out before the provider finishes waterfall lookups.
- Uncapped enrichment loops silently burn thousands of dollars in overage credits on low-priority contacts.
- Returning raw provider arrays often stores office switchboards instead of high-connect mobile numbers.

---

## Operational Capacity & Spend Control Model

> *Note: Numbers below are taken directly from the workflow's enforced budget gates, cron schedule, and backoff timers.*

| Control Parameter | Configured Value | Business Impact |
|---|---|---|
| **Hard Monthly Spend Gate** | Checks month-to-date CRM phones found before every batch; halts at **`10,000 credits/mo` (~`500` enriched numbers)** | **Zero surprise API overage bills** |
| **Proactive Balance Alert** | Daily `08:30 AM` Mon–Fri credit balance check fires Slack warning below **`400 credits` (~`20` lookups)** | Prevents outbound dialer starvation before credits hit zero |
| **Execution Cadence** | Runs every **15 minutes**, `07:00–19:00` Mon–Fri (`*/15 7-19 * * 1-5` = **52 scheduled runs/weekday**) | Keeps fresh signal contacts dial-ready throughout business hours |
| **Async Backoff Tolerance** | **3-stage polling** (`20s → 40s → 60s` = `120s` total async window) + 5 error-handled branches | Eliminates premature timeouts without wasting compute |
| **Connect-Rate Optimization** | Regex parser filters valid numbers and prioritizes **mobile prefixes over landlines** | Increases rep live-answer rate per cold call |

---

## Visual Architecture

### Execution Flow

```mermaid
flowchart LR
  C[Every 15 Min Mon-Fri 07h-19h] --> B[HubSpot: Count Enriched Phones This Month]
  B --> G{Under 500/Mo Cap?}
  G -- No --> STOP[Halt: Monthly Budget Cap Reached]
  G -- Yes --> S[Search Missing-Phone Signal Contacts]
  S --> P[Start Async Phone Lookup]
  P --> W1[Wait 20s -> Poll 1]
  W1 -- Done --> EX[Extract & Rank Mobile First]
  W1 -- Pending --> W2[Wait 40s -> Poll 2]
  W2 -- Done --> EX
  W2 -- Pending --> W3[Wait 60s -> Poll 3]
  W3 -- Done --> EX
  W3 -- Pending --> DEF[Defer to Next 15-Min Run]
  EX --> HS[Write Phone + Source + Date to HubSpot]
```

---

## Repository Contents

| File | Schedule | Nodes | Responsibility |
|---|---|---|---|
| [`01-async-waterfall-phone-enrichment.json`](workflows/01-async-waterfall-phone-enrichment.json) | `*/15 7-19 * * 1-5` | 19 | Enforces monthly cap, batches un-enriched leads, runs 20s/40s/60s async polling with 5 error-handled paths, ranks mobile numbers first, and updates HubSpot. |
| [`02-daily-credit-balance-alert.json`](workflows/02-daily-credit-balance-alert.json) | `30 8 * * 1-5` | 4 | Checks Lemlist `/api/team/credits` every weekday morning and notifies Slack `#ops-alerts` if balance `< 400`. |

---

## Setup & Configuration

1. Import both JSON files from [`workflows/`](workflows/) into n8n.
2. Attach **HubSpot App Token**, **Lemlist API**, and **Slack Bot Token** credentials.
3. Adjust phone regex rules in `Extract & Rank Mobile First` if targeting regions outside `+33` / EU formats, and configure thresholds in [`.env.example`](.env.example).

---

## Author & License

Built by **Ala Bahri** · [GitHub](https://github.com/alabahri) · Released under the [MIT License](LICENSE).
