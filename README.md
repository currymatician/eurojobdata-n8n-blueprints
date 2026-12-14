# EuroJobData Free n8n Automation Blueprints (DACH & Global)

Ready-to-import, zero-secret **n8n workflow templates** powered by [EuroJobData Apify Actors](https://apify.com/eurojobdata) — built for product teams, e-commerce operators, car dealers, real-estate investors, and DACH B2B agencies.

All flagship blueprints (`01`–`06`) include **in-canvas setup sticky notes**, centralized **Edit Fields (`Set`) configuration**, automatic **workflow static-data deduplication**, **HTTP Bearer Auth** (no hardcoded API keys), and ready-to-connect **Google Sheets, Slack, and Telegram** outputs.

---

## Flagship n8n Creator Hub Blueprints

| # | Workflow Blueprint | Apify Actor(s) Used | Trigger & Output | Ideal For |
|---|---|---|---|---|
| **01** | [Apple App Store 1–2★ Competitor Complaints Radar](./n8n-01-app-store-competitor-complaints-radar.json) | [`app-store-intelligence`](https://apify.com/eurojobdata/app-store-intelligence) | Daily 08:00 → Google Sheets + Slack | Product Managers, ASO & SaaS Growth |
| **02** | [B2B Website Tech Stack, ATS & AI Readiness (`llms.txt`) Enricher](./n8n-02-b2b-website-tech-ats-ai-audit-sheets.json) | [`website-tech-seo-ai-audit`](https://apify.com/eurojobdata/website-tech-seo-ai-audit) | Weekly / On-Demand → Google Sheets + Slack | SEO/AI Agencies, B2B Outbound & Clay/n8n |
| **03** | [Shopify Competitor Price Drop, Discount & Stock-Out Monitor](./n8n-03-shopify-competitor-price-stock-monitor.json) | [`shopify-store-intelligence`](https://apify.com/eurojobdata/shopify-store-intelligence) | Daily 07:30 → Google Sheets + Slack | D2C E-Commerce Brands & Pricing Teams |
| **04** | [mobile.de & AutoScout24 Car Deal Sniper (DE/AT/EU)](./n8n-04-mobile-de-autoscout24-car-deal-sniper.json) | [`mobile-de-car-listings`](https://apify.com/eurojobdata/mobile-de-car-listings) + [`autoscout24-dach-cars`](https://apify.com/eurojobdata/autoscout24-dach-cars) | Every 30 min → Telegram + Google Sheets | Car Dealerships, Exporters & Used-Car Buyers |
| **05** | [ImmoScout24 New Apartment & Real Estate Alert Bot (`EUR/m²`)](./n8n-05-immoscout24-new-apartment-telegram-alert.json) | [`immoscout24-dach-listings`](https://apify.com/eurojobdata/immoscout24-dach-listings) | Every 30 min → Telegram + Google Sheets | German Apartment Hunters, Investors & PropTech |
| **06** | [DACH B2B Outbound Pipeline: Hiring Signals + § 5 DDG Impressum & LEI](./n8n-06-dach-hiring-impressum-crm-pipeline.json) | [`company-hiring-signals`](https://apify.com/eurojobdata/company-hiring-signals) + [`dach-b2b-lead-enricher`](https://apify.com/eurojobdata/dach-b2b-lead-enricher) | Weekdays 07:00 → Google Sheets + Slack | DACH B2B Agencies, Recruiting & Sales |

*Additional lightweight starter JSONs included: [`n8n-ios-android-churn-radar.json`](./n8n-ios-android-churn-radar.json) and [`n8n-gelbeseiten-dach-leads.json`](./n8n-gelbeseiten-dach-leads.json).*

---

## 60-Second Setup in n8n
1. Open n8n → **Workflows → Import from File** → pick any `.json` file above.
2. Create one reusable **HTTP Bearer Auth** credential in n8n using your free [Apify API token](https://console.apify.com/settings/integrations) and attach it to the Apify HTTP Request node(s).
3. Edit the single **Configure ...** node at the start of the workflow (App IDs, domains, Shopify stores, car filters, city, or Slack/Telegram destination).
4. Click **Test workflow** once manually, verify the output, and toggle **Active**.

---

## Full EuroJobData Apify Portfolio
Explore all 20 DACH & Global Pay-Per-Event APIs (with automatic Bronze–Diamond volume discounts up to −40%):  
👉 **[https://apify.com/eurojobdata](https://apify.com/eurojobdata)**
