# B2B Lead Generation Pipeline

Automated n8n workflow that scrapes, enriches, scores, deduplicates, and delivers qualified B2B leads to Google Sheets — with Telegram notifications on completion.

## What It Does

1. **Scrape** — Pulls leads from Apify actors based on target criteria (company size, industry, geography)
2. **Enrich** — Standardizes and normalizes incoming data across sources using a guardrail pipeline
3. **Score** — Assigns a quality score per lead across 5 dimensions:
   - Email validation (40 pts) — valid format + verified
   - Full name (15 pts) — first and last name present
   - Job information (15 pts) — title and seniority level
   - Company data (15 pts) — name, website, size
   - Contact details (10 pts) — mobile number
   - LinkedIn profile (5 pts)
4. **Deduplicate** — Checks against existing records using 3-layer matching:
   - Exact email match
   - Name + company match (catches email variations)
   - LinkedIn URL match (for leads without email)
5. **Deliver** — Writes qualified leads to Google Sheets, sends a Telegram summary

## Architecture

```
[Apify Scraper]
      |
[Standardize / Guardrail]
      |
[Score leads]
      |
[Deduplicate — Email / Name+Company / LinkedIn]
      |
[Write to Google Sheets]  →  [Telegram notification]
```

## Tech Stack

| Component | Technology |
|---|---|
| Workflow engine | n8n |
| Data scraping | Apify |
| Output storage | Google Sheets |
| Notifications | Telegram Bot |
| Node count | 38 nodes |

## How to Import

1. Open your n8n instance
2. Go to **Workflows** → **Import from file**
3. Select [`workflow.json`](workflow.json)
4. Configure credentials: Apify API key, Google Sheets OAuth, Telegram Bot token
5. Activate the workflow

## Triggers

- **Manual** — run on demand from the n8n UI
- **Form** — accepts target criteria via a web form trigger
- **Sub-workflow** — can be called from a parent orchestrator workflow
