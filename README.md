# EuroJobData Free n8n Automation Blueprints (DACH B2B & Global)

Ready-to-import, zero-secret **n8n workflow templates** powered by [EuroJobData Apify Actors](https://apify.com/eurojobdata) — built for **DACH B2B outbound teams, recruiting agencies, Clay/Make/n8n builders, product teams, and e-commerce operators**.

All flagship blueprints (`01`–`06`) include **in-canvas setup sticky notes**, centralized **Edit Fields (`Set`) configuration**, automatic **workflow static-data deduplication**, **HTTP Bearer Auth** (no hardcoded API keys), **GDPR corporate-only data handling** (zero personal PII), and ready-to-connect **Google Sheets & Slack** outputs.

---

## Flagship n8n Creator Hub Blueprints

| # | Workflow Blueprint | Apify Actor(s) Used | Trigger & Output | Ideal For |
|---|---|---|---|---|
| **01** | [Apple App Store 1–2★ Competitor Complaints Radar](./n8n-01-app-store-competitor-complaints-radar.json) | [`app-store-intelligence`](https://apify.com/eurojobdata/app-store-intelligence) | Daily 08:00 → Google Sheets + Slack | Product Managers, ASO & SaaS Growth |
| **02** | [B2B Website Tech Stack, ATS & AI Readiness (`llms.txt`) Enricher](./n8n-02-b2b-website-tech-ats-ai-audit-sheets.json) | [`website-tech-seo-ai-audit`](https://apify.com/eurojobdata/website-tech-seo-ai-audit) | Weekly / On-Demand → Google Sheets + Slack | SEO/AI Agencies, B2B Outbound & Clay/n8n |
| **03** | [Shopify Competitor Price Drop, Discount & Stock-Out Monitor](./n8n-03-shopify-competitor-price-stock-monitor.json) | [`shopify-store-intelligence`](https://apify.com/eurojobdata/shopify-store-intelligence) | Daily 07:30 → Google Sheets + Slack | D2C E-Commerce Brands & Pricing Teams |
| **04** | [DACH B2B Sales Intent: Hiring Surge + JD Tech-Stack Trigger (13 ATS)](./n8n-04-dach-hiring-surge-techstack-sales-trigger.json) | [`company-hiring-signals`](https://apify.com/eurojobdata/company-hiring-signals) | Weekdays 07:30 → Google Sheets + Slack | B2B SaaS Sales, Clay/n8n Outbound & VC Sourcing |
| **05** | [Daily DACH Career-Site Recruiter Feed (Personio, softgarden, JOIN & 13 ATS)](./n8n-05-dach-personio-softgarden-recruiter-feed.json) | [`career-site-jobs`](https://apify.com/eurojobdata/career-site-jobs) | Weekdays 08:00 → Google Sheets + Slack | DACH Recruiting Agencies, Executive Search & Job Boards |
| **06** | [DACH B2B Outbound Pipeline: Hiring Signals + GDPR-Safe Corporate Impressum & LEI](./n8n-06-dach-hiring-impressum-crm-pipeline.json) | [`company-hiring-signals`](https://apify.com/eurojobdata/company-hiring-signals) + [`dach-b2b-lead-enricher`](https://apify.com/eurojobdata/dach-b2b-lead-enricher) | Weekdays 07:00 → Google Sheets + Slack | DACH B2B Agencies, Outbound & CRM Enrichment |

*Additional lightweight starter JSON included: [`n8n-ios-android-churn-radar.json`](./n8n-ios-android-churn-radar.json).*

---

## 60-Second Setup in n8n
1. Open n8n → **Workflows → Import from File** → pick any `.json` file above.
2. Create one reusable **HTTP Bearer Auth** credential in n8n using your free [Apify API token](https://console.apify.com/settings/integrations) and attach it to the Apify HTTP Request node(s).
3. Edit the single **Configure ...** node at the start of the workflow (countries, JD `techStack`, ATS list, domains, Shopify stores, App IDs, or Slack channel).
4. Click **Test workflow** once manually, verify the output, and toggle **Active**.

---

## Full EuroJobData Apify Portfolio
Explore all 14 clean DACH & Global Pay-Per-Event APIs (built on our daily 13-ATS European career-site index + public corporate/open-data APIs, with automatic Bronze–Diamond volume discounts up to −40%):  
👉 **[https://apify.com/eurojobdata](https://apify.com/eurojobdata)**
