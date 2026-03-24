# CRM Lead Enrichment Workflow — n8n Template

## What it does
Takes a list of cold leads (name + company) → enriches with company data, LinkedIn profile hints, and enrichment scores → outputs a warm lead list ready for outreach.

## Use case
Instead of buying expensive lead lists, you feed this clean company names and it enriches them automatically — saving hours of manual research.

## Workflow steps
1. **Trigger**: Manual CSV upload or Google Sheets row
2. **HTTP Request**: Query Clearbit API (free tier) or simulated enrichment
3. **Company Data**: Enrich with industry, employee count, funding stage
4. **Scoring Node**: Score leads based on company size + funding
5. **Output**: Write enriched data to Google Sheets or Notion CRM page

## Required credentials
- n8n (free, self-hosted or cloud)
- Clearbit API key (free tier: 50 lookups/mo)
- Google Sheets API (optional)

## Estimated setup time
45–60 minutes to first enriched output.

## Revenue potential
Sell as template on Gumroad for $29–49. Target buyers: SDRs, recruiters, small agency owners doing outbound.
