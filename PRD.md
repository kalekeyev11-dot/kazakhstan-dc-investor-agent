#Product Requirements Document

## Kazakhstan Data Center Investor Intelligence Agent

**Version:** 1.0
**Date:** July 4, 2026
**Owner:** Yersultan
**Status:** Draft for review

---

## 1. Executive Summary

The Kazakhstan Data Center Investor Intelligence Agent is an autonomous, continuously-updating investment intelligence platform that identifies, evaluates, ranks, and monitors global investors — hyperscalers, colocation providers, GPU cloud providers, infrastructure funds, sovereign wealth funds, private equity firms, telecom operators, and power/renewable energy developers — who could plausibly invest in or develop data center capacity in Kazakhstan.

The product is not a chatbot. It is a always-on research and scoring system that behaves like a McKinsey infrastructure consultant, an investment bank's coverage team, and a market-intelligence desk combined: it tracks deal flow worldwide, scores each company's fit for Kazakhstan using a proprietary model, and produces government- and sovereign-fund-ready outputs (memos, SWOT/PESTLE, scorecards, meeting briefs) on demand and on a daily cadence.

## 2. Background & Problem Statement

Kazakhstan is actively courting global digital infrastructure capital (e.g., the Ekibastuz "Data Center Valley" package with Firebird/Nvidia, the Kazakhtelecom–China Energy 100MW JV, GK Hyperscale's Astana/Temirtau builds, Masdar's and ACWA Power's renewable buildouts feeding future DC power demand). Government agencies (Ministry of Digital Development, AIFC, Samruk-Kazyna, Kazakh Invest) currently track this landscape manually and reactively — through news, conferences, and ad hoc outreach.

There is no single system that:
- Continuously maps the global universe of data center investors,
- Filters that universe down to who is realistically a Kazakhstan prospect,
- Scores and ranks prospects using consistent, defensible criteria,
- Packages the analysis into outputs a minister, sovereign fund officer, or investment promotion agency can act on immediately.

This product closes that gap.

## 3. Goals & Objectives

1. Identify companies worldwide that invest in or develop data center / digital infrastructure capacity.
2. Track, in near-real-time: new investments, M&A, joint ventures, hyperscale expansions, AI infrastructure projects, GPU cluster buildouts, new cloud regions, digital infrastructure fund activity, and greenfield developments.
3. Determine, for each company, whether Kazakhstan is a plausible next market.
4. Score every tracked company against a proprietary "Kazakhstan Fit" model.
5. Produce executive-ready reports suitable for government officials, sovereign wealth funds, and investment promotion agencies.
6. Maintain this as a living system: daily scans, daily briefings, automatic re-ranking as news breaks.

### Success Metrics (KPIs)

| Metric | Target (Year 1) |
|---|---|
| Companies tracked | 300–500 (from ~40 at MVP) |
| Daily news sources scanned | 50+ |
| Time to detect a relevant new deal | < 24 hours from publication |
| Investment memos generated | On-demand, < 2 minutes per company |
| User-validated score accuracy (analyst review) | ≥ 80% agreement with human analyst ranking |
| Government/SWF users onboarded | 5–10 named accounts |
| Confirmed introductions/meetings facilitated | Tracked via CRM funnel, target 10+ in Year 1 |

## 4. Target Users / Personas

- **Government investment promotion officers** (e.g., Kazakh Invest, Ministry of Digital Development) — need a ranked target list, talking points, and incentive levers.
- **Sovereign wealth fund analysts** (e.g., Samruk-Kazyna) — need co-investment candidates, risk-adjusted scoring, and deal comparables.
- **AIFC business development team** — need investor profiles and engagement strategy to court capital into the financial center's legal/tax wrapper.
- **Ministers / executive briefing consumers** — need a 1-page executive summary and meeting brief, not raw data.
- **Internal analysts** — need the underlying CRM, scoring detail, and news feed to do the research the outputs are built from.

## 5. Scope

### In Scope (Platform Capabilities)
- Investor identification & classification (7 categories, expandable)
- Continuous news/deal monitoring across public sources
- Country-fit and company-fit scoring engine
- Country analysis module (power, connectivity, incentives, regulatory, climate, etc.)
- CRM layer (profiles, decision-makers, advisors, history, engagement stage)
- Automated report generation (memo, SWOT, PESTLE, risk matrix, scorecard, meeting brief)
- Interactive dashboard (ranking, maps, funnel, news feed, action tracker)
- Daily automation (scan → detect → re-rank → brief → alert)

### Out of Scope (v1)
- Non-public/paid data feeds requiring enterprise contracts (Bloomberg Terminal, PitchBook, full Crunchbase Pro) — architecture supports plugging these in later; MVP uses public web/news sources only.
- Outbound outreach automation (sending emails/LinkedIn messages to investors) — the system prepares materials; humans execute outreach.
- Legal/financial transaction execution — the system never executes trades, signs, or moves money; it only informs decisions.
- Countries other than Kazakhstan for the fit-scoring engine (architecture is designed to be extensible to other Central Asian markets later).

## 6. Investor Universe & Classification

The agent classifies every tracked company into one of the following categories (list is seed data, not a hard limit — new entrants are auto-classified by the agent):

**Hyperscalers:** AWS, Microsoft Azure, Google Cloud, Oracle Cloud, Alibaba Cloud, Tencent Cloud, Huawei Cloud

**Colocation Providers:** Equinix, Digital Realty, NTT, ST Telemedia (STT GDC), Keppel DC, EdgeConneX, Vantage Data Centers, Yondr, AirTrunk, Princeton Digital Group, GDS Holdings, BDx, CtrlS, Chindata

**GPU Cloud Providers:** CoreWeave, Lambda, Crusoe Energy, Nebius, Together AI, Fluidstack, Vultr

**Infrastructure Funds / Private Equity / Pension Funds:** Blackstone, KKR, Brookfield Infrastructure, DigitalBridge, Macquarie Asset Management, Global Infrastructure Partners

**Sovereign Wealth Funds:** Mubadala, QIA, PIF, Temasek, ADQ

**Telecom Operators:** Kazakhtelecom, China Telecom, China Mobile, China Unicom

**Power Companies / Renewable Energy Developers:** Masdar, ACWA Power, TotalEnergies, China Energy (Overseas Investment)

Each company record additionally carries: current countries of operation, countries under evaluation, exited countries, pipeline projects, stated future regions, investment strategy, power requirements, preferred markets, political risk tolerance, preferred partnership model, typical CAPEX, typical project size, preferred ownership structure, preferred financing model.

## 7. Data Sources

The agent continuously monitors (MVP = public sources only; Post-MVP = paid feeds):

Company websites and press releases, LinkedIn, Crunchbase, Google News, Reuters, Financial Times, Data Center Dynamics, Capacity Media, DatacenterHawk, TechCrunch, government investment agency releases (Kazakh Invest, AIFC, Ministry of Digital Development), annual reports, SEC filings, investor presentations, construction/permit announcements, energy infrastructure news, AI infrastructure and GPU deployment announcements.

Post-MVP: Bloomberg, PitchBook, satellite imagery change-detection for construction tracking.

## 8. Kazakhstan Matching Engine — Scoring Methodology

### 8.1 Country Readiness Factors (constant baseline, re-scored quarterly)

Each factor is scored 0–100 based on the latest available public data, with sourcing and a confidence flag (data quality varies — e.g., electricity pricing figures conflict across sources and are flagged accordingly).

| Factor | Illustrative Score (2026 baseline) | Basis |
|---|---|---|
| Power availability | 55 | Grid in transition; national deficit targeted to close by Q1 2027; 26.7GW installed, aging fleet |
| Electricity price | 60 | Industrial tariffs directionally competitive but figures conflict by zone/consumer class |
| Renewable energy access | 60 | 3.5GW installed, 15% target by 2030, 6.7GW pipeline under auction |
| Political stability | 65 | S&P BBB-, Fitch BBB, Moody's Baa1, stable outlook; fiscal deficit widening is a watch item |
| Government incentives | 70 | Astana Hub, AIFC 50-year tax regime, active "Data Center Valley" government push |
| Fiber / international connectivity | 60 | Trans-Caspian Fiber Optic cable under construction (target end-2026), Digital Silk Way routing |
| Land availability | 80 | Government actively marketing large land reserves (e.g., Ekibastuz/Pavlodar) |
| Water availability | 45 | Data gap; south/Aral basin water stress is a known regional risk |
| Climate / cooling efficiency | 75 | Cold continental winters favor free-air cooling; hybrid systems needed for summer |
| Regional cloud/AI demand | 65 | China Mobile using a KZ facility as Central Asia hub; Freedom AI Supercluster; Alem.Cloud |
| Regulatory environment | 55 | New data localization law is a double-edged driver (in-country demand vs. compliance burden) |
| Cross-border connectivity (transit) | 75 | Belt & Road digital corridor role via Trans-Caspian route |

**Composite Country Readiness Score: ~64/100 — "Emerging, High Momentum."**

### 8.2 Company-Specific Fit Model

Each tracked company receives four 0–100 pillar scores, weighted into a single **Kazakhstan Investment Probability**:

- **Confirmed Engagement (35%)** — Does this company already have a signed deal, MOU, public negotiation, or documented interest in Kazakhstan? (Highest-weighted — revealed preference beats stated strategy.)
- **Strategic Fit (25%)** — Does the company's business model align with Kazakhstan's specific strengths (energy-first site selection, emerging-market/CIS expansion pattern, sovereign-capital partnership model)?
- **Country Fit (20%)** — How well does this company's demand profile match Kazakhstan's readiness profile (e.g., a GPU cloud provider benefits more from cheap land/power than a metro-interconnection colocation player does)?
- **Financial Capacity & Risk Appetite (20%)** — Does the company have the balance sheet and emerging-market risk tolerance to fund a $200M–$5B+ project in a BBB-rated frontier market?

```
Probability = 0.35 × Confirmed Engagement
            + 0.25 × Strategic Fit
            + 0.20 × Country Fit
            + 0.20 × Financial Capacity
```

Output format per company:

```
Probability: 87%
Reasons:
 • Large renewable energy potential
 • Central Asian expansion opportunity
 • Low cooling costs
 • Government support
Risks:
 • Limited cloud demand
 • Grid constraints
 • Regulatory uncertainty
```

### 8.3 Illustrative Scored Universe (from initial research pass, July 2026)

Highest-probability confirmed/active players: Kazakhtelecom (~93%), Masdar (~92%), China Energy Overseas Investment (~88%), ACWA Power (~87%), China Mobile (~84%), Microsoft Azure (~90%), China Telecom (~77%), Mubadala (~78%), TotalEnergies (~75%).

Strong speculative fits (model aligns, engagement not yet confirmed): Nebius (~62%), GDS/DayOne (~61%), Crusoe Energy (~57%), Fluidstack (~54%), Google Cloud (~68%), AWS (~67%).

Lower near-term fits (global scale but no CIS/EM pattern): Equinix, Digital Realty, Oracle, CoreWeave, Lambda, Blackstone, KKR — roughly 25–42% range.

Full dataset (40 companies) is maintained in the platform database, not this document; see Section 12 (Data Model).

## 9. Investment Prioritization

Investors are ranked using a composite of: strategic fit, investment capacity, likelihood to invest (probability score), market timing, expansion strategy alignment, previous investment behavior, risk appetite, relationship complexity (how many intermediaries/relationships needed to reach a decision-maker), estimated project size, and expected timeline to decision.

Output: a ranked, filterable investor league table with drill-down into every underlying factor.

## 10. CRM Requirements

For every tracked investor, the system maintains:

Company profile, headquarters, decision-makers and executives, investment team, infrastructure/engineering team, regional offices, known advisors, known EPC contractors, known technology partners, known financing partners, known legal firms, previous government partnerships, recent news feed, investment history, and a recommended entry strategy into Kazakhstan. Engagement stage (identified → researched → contacted → in dialogue → term sheet → closed) is tracked per company, with an action tracker for next steps and owners.

## 11. Automated Outputs

On demand, per company or portfolio, the agent generates:

Investment memo, executive summary, SWOT analysis, PESTLE analysis, risk matrix, investment scorecard, full company profile, recommended engagement strategy, meeting brief, talking points, suggested questions to ask, potential incentives to offer, and negotiation strategy notes.

All outputs are generated as polished documents (Word/PDF) suitable for direct use in a government or sovereign-fund meeting, not raw text dumps.

## 12. Dashboard Requirements

Interactive dashboard containing: global investment map, Kazakhstan pipeline map, investor ranking table, country comparison view (Kazakhstan vs. regional competitors — Uzbekistan, UAE, Saudi Arabia), recent news feed, investment probability distribution, project timeline view, investment funnel (identified → closed), relationship status tracker, and an action tracker for outstanding follow-ups.

MVP delivers this as a single self-contained interactive HTML view backed by the research database; production version connects live to the backend API described below.

## 13. Automation Requirements (Daily Cycle)

Every day, the agent should: scan configured news/data sources, detect new investments or announcements relevant to tracked companies or Kazakhstan, recompute affected scores and rankings, identify companies entering new markets (signal for expansion pattern matching), generate a daily briefing document, highlight major opportunities, and alert designated users about strategic announcements (e.g., a hyperscaler entering a neighboring CIS market, a new SWF-backed DC fund closing).

## 14. System Architecture

**Frontend:** Web dashboard (React), rendering ranking tables, maps, charts, and CRM views; consumes backend API.

**Backend:** API service layer (e.g., Python/FastAPI or Node/NestJS) orchestrating: ingestion pipeline, scoring engine, CRM data access, report generation, and auth.

**LLM Orchestration:** Agent framework coordinating specialized sub-agents (see Section 15) for research, scoring, and report drafting; uses tool-calling for web search, database reads/writes, and document generation.

**Vector Database:** Stores embedded news articles, filings, and company documents for semantic retrieval (RAG) when generating memos or answering ad hoc questions.

**Knowledge Graph:** Links companies ↔ people (executives, advisors) ↔ deals ↔ countries ↔ partners (EPC, legal, financing) to support relationship-complexity scoring and "who knows whom" queries.

**RAG Pipeline:** Retrieves relevant chunks (news, filings, prior memos) at generation time to ground every output in sourced facts, with citations.

**Web Crawling / News Monitoring:** Scheduled crawlers/news-API pollers per source list in Section 7; deduplication and relevance filtering before ingestion.

**Embedding Strategy:** Chunk-level embeddings for news/filings; company-level embeddings for similarity-based "who else looks like this investor" queries.

**Memory:** Long-term structured memory in the relational DB (facts, scores, history); short-term working memory in the orchestration layer for multi-step research tasks.

**Workflow Automation:** Scheduled jobs (daily scan, weekly re-rank, quarterly country-factor refresh) plus event-triggered workflows (new-deal detected → re-score → alert).

**APIs:** Internal REST/GraphQL API for frontend; external API for programmatic access (e.g., for AIFC or Kazakh Invest to pull rankings into their own systems).

**Authentication:** Role-based access (analyst, government user, admin); SSO support for institutional users.

**Cloud Deployment:** Containerized services (Docker), deployed on a managed cloud (AWS/Azure/GCP), with the vector DB and relational DB as managed services.

## 15. Multi-Agent Workflow

1. **Discovery Agent** — scans news/sources, identifies new companies or deal events, proposes classification.
2. **Research Agent** — enriches a company record (profile, CRM fields, financials, footprint) using RAG + web search.
3. **Scoring Agent** — computes/updates the four-pillar probability score and country-fit alignment.
4. **Country Intelligence Agent** — maintains the Kazakhstan country-readiness factor set, refreshed quarterly or on major news (e.g., new power plant commissioned, new law passed).
5. **Report Generation Agent** — assembles memos, SWOT/PESTLE, scorecards, and meeting briefs from structured data + RAG context.
6. **Alerting Agent** — monitors for high-significance events and pushes daily briefings/alerts.
7. **Orchestrator** — sequences the above, resolves conflicts (e.g., duplicate company records), and owns the daily automation cycle.

## 16. Data Model (Summary)

Core entities: `Company`, `Category`, `CountryFootprint` (company × country, with status: active/evaluating/exited/pipeline), `Deal` (M&A, JV, greenfield, investment round), `Person` (executives, advisors), `Partner` (EPC, legal, financing, technology — linked to companies via role), `Score` (versioned, per company, per pillar, with timestamp and source citations), `CountryFactor` (Kazakhstan readiness factors, versioned quarterly), `NewsItem` (source, url, date, related company/deal, embedding reference), `EngagementStage` (CRM funnel status per company), `Report` (generated artifact, type, company, date), `ActionItem` (task, owner, due date, related company).

Full relational schema (tables, keys, indexes) to be delivered as a separate technical artifact during implementation.

## 17. Technology Stack (Recommended)

Frontend: React + Tailwind + charting (Chart.js/Recharts) + mapping (Mapbox/Leaflet).
Backend: Python (FastAPI) for ML/agent-heavy services; Node for lightweight API/BFF layer if needed.
LLM: Claude (orchestration + generation), tool-use for search/retrieval.
Vector DB: pgvector (simplest, co-located with relational data) or a managed vector store if scale demands it.
Relational DB: PostgreSQL.
Knowledge Graph: modeled in Postgres (adjacency tables) at MVP scale; graph DB (Neo4j) if relationship complexity grows significantly.
Search/News: NewsAPI-class aggregator + targeted scrapers for named trade press (DCD, Capacity Media).
Workflow/Scheduling: cron-based scheduler or a workflow engine (Temporal/Airflow) as volume grows.
Deployment: Docker containers on AWS/Azure/GCP; managed Postgres; object storage for generated reports.
Auth: OAuth2/SSO (e.g., via Auth0 or cloud-native identity).

## 18. Cost Estimate (Directional, MVP → Year 1)

| Item | MVP (one-time + first 3 months) | Steady State (Annual, Year 1) |
|---|---|---|
| LLM API usage (research, scoring, generation) | $1,500–4,000 | $15,000–40,000 |
| News/data APIs (public tier) | $0–500/mo | $6,000–15,000 |
| Cloud hosting (compute, DB, vector store) | $500–1,500/mo | $10,000–20,000 |
| Frontend/dashboard hosting | Included above | Included above |
| Engineering (build-out, 1–2 engineers) | $30,000–60,000 (one-time) | Ongoing maintenance ~$40,000–80,000 |
| Paid data upgrade path (PitchBook/Bloomberg, optional) | N/A | $30,000–150,000+ if added |

These are directional planning figures, not vendor quotes — validate against current pricing before budgeting.

## 19. MVP Roadmap (0–3 Months)

1. Static/manual-refresh investor database (~40 companies, seeded from research) with the four-pillar scoring model.
2. Single-file interactive dashboard (ranking table, filters, company detail, charts) — no live backend required.
3. On-demand report generation (memo, scorecard, SWOT) for any company in the database, generated via LLM from structured data.
4. Manual weekly research refresh (analyst + agent-assisted web search) in place of full automation.

## 20. Future Roadmap (3–18 Months)

- Automated daily news ingestion and re-scoring pipeline.
- Full CRM with relationship-complexity graph and engagement funnel.
- Live dashboard backed by real database and API (replacing static file).
- Expansion of tracked universe to 300–500 companies.
- Extension of the country-fit engine to benchmark Kazakhstan against regional competitors (Uzbekistan, UAE, Saudi Arabia) for comparative pitches.
- Paid data source integration (PitchBook, Bloomberg) for deeper deal-flow visibility.
- Outreach-support tooling (not automated sending) — draft emails/LinkedIn messages for human review.
- Multi-country version of the platform for other Central Asian markets.

## 21. Risks & Assumptions

- **Data quality risk:** Public sources conflict (e.g., Kazakhstan electricity pricing figures vary by source) — every factual claim in generated outputs must carry a source citation and confidence flag.
- **Scoring subjectivity risk:** The four-pillar model is a structured heuristic, not a validated predictive model — it should be presented as a decision-support tool and periodically back-tested against real outcomes (did high-probability companies actually engage?).
- **Source access risk:** Some valuable sources (Bloomberg, PitchBook, Crunchbase Pro) require paid licenses not included in MVP scope.
- **Legal/compliance:** No automated outreach or negotiation on Anthropic's/Claude's part; the system informs human decision-makers only.
- **Political sensitivity:** Outputs are intended for government/sovereign-fund use; content must remain factual and evenhanded, avoiding overstated claims about companies' intentions absent public confirmation.

## 22. Deliverables Checklist

1. System architecture (Section 14) — delivered
2. Database schema — to be delivered as technical artifact
3. Agent architecture (Section 15) — delivered
4. Multi-agent workflow (Section 15) — delivered
5. UI wireframes — to be delivered alongside dashboard build
6. Technology stack (Section 17) — delivered
7. Folder structure — to be delivered with codebase
8. MVP roadmap (Section 19) — delivered
9. Future roadmap (Section 20) — delivered
10. Prompt architecture — to be delivered as technical artifact
11. Data model (Section 16) — delivered
12. Scoring methodology (Section 8) — delivered
13. Recommended APIs (Section 7, 17) — delivered
14. Cost estimate (Section 18) — delivered
15. Deployment guide — to be delivered with codebase

---

*This PRD synthesizes the original product brief with initial market research (July 2026) on both the global investor universe and Kazakhstan's data center investment environment. Figures marked as "illustrative" or "directional" should be revalidated before being used in external-facing government or investor materials.*
