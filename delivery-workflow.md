SKILL.md for leadscape-delivery
# LeadScape Delivery Workflow

**Purpose:** Deliver 50 qualified home service leads per week to a paying client.
**Trigger:** Client signs up → configure niche/area → cron runs weekly → leads delivered to shared Google Sheet.

## Setup (One-Time Per Client)

1. Get from client: niche (plumbing/HVAC/appliance/etc), metro area, radius
2. Configure the fieldset:
   - Niche keywords
   - Target cities/zip codes
   - Lead types (commercial properties, HOAs, permit triggers, negative review signals)
3. Create a shared Google Sheet with columns:
   - Business/Property Name | Phone | Address | Need Signal | Source | Score | Contacted? (client fills)
4. Set up weekly cron job that runs the scrape and populates the sheet

## Weekly Delivery Cron Prompt

```
Scrape for [NICHE] businesses in [AREA] that show signals of needing service.
Targets: commercial properties, HOAs, property managers, businesses with recent negative reviews of competitors in the area, new construction permits in [AREA].

For each lead found, provide:
1. Business/property name
2. Phone number
3. Address
4. What signal shows they need [NICHE] service
5. Source URL
6. Quality score (A = hot lead, B = warm, C = explore)

Deliver 50 leads minimum. Format as clean structured data.
Deduplicate against previously delivered leads.
```

## Pricing Structure

- $497/mo — 50 leads/week, 1 niche, 1 metro area
- $997 one-time — 200-lead deep dive, full market analysis
- ~$2-5/mo delivery cost per client (API tokens only)

## Known Sources to Scrape

- Google Maps (business listings without websites)
- Yelp (recent negative reviews of competitors)
- Angi (businesses requesting quotes)
- Local permit databases (new construction)
- Property management directories
- HOA listings
- Commercial real estate listings
- LinkedIn (property managers, facility directors)
